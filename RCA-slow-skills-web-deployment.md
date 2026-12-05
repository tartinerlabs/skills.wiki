# RCA: slow skills-web deployment

As of 5 December 2026. Fixed in [#255](https://github.com/tartinerlabs/skills/pull/255), merged the same day.

## Summary

A production deployment of the directory site (`skills-web`, commit `e0c2753`) took about 2m39s to go live, against 15–25s for cached deployments. Static page generation took 101s of that.

The root cause was that the site's skills loader spawned `git log` once per skill on every call and was never memoized. Redeploying without cache exposed the full cost.

The fix removes `git` from the build by storing each skill's `added` date in the catalog. The first production build after the merge generated 50 pages in 4.6s and was live about 34s after it started.

## Timeline

Times are UTC on 5 December 2026, from the slow deployment's build log. The build ran on a 2-core, 8 GB machine.

| Time | Event | Duration |
| --- | --- | --- |
| 10:04:11 | Deployment created | |
| 10:04:12 | Clone; build cache skipped ("triggered without cache") | 1.4s |
| 10:04:16 | Dependency install, nothing reused | 14.4s |
| 10:04:34 | `turbo run build`; both tasks "cache bypass, force executing" | |
| 10:04:38 | Compile | 14.8s |
| 10:04:53 | TypeScript | 3.7s |
| 10:04:58 | Static page generation, 29 pages on 1 worker | 101s |
| 10:06:41 | Build completed | |
| 10:06:50 | Deployment completed | 9s upload |

## Root cause

`getSkills()` in `apps/web/src/lib/skills.ts` spawned one blocking `git` process per skill, and every page and social card called it again.

- **Per-skill git spawn:** `firstAdded()` ran `git log --diff-filter=A --follow` synchronously for each skill's `SKILL.md` to get its "added" date. The date was only used by the directory's "Newest" sort.
- **No memoization:** `getSkills()` repeated this for all 20 skills on every call.
- **Many callers:** the home page called it once, `skills/[name]/page.tsx` twice (metadata and page), and `skills/[name]/opengraph-image.tsx` twice (image metadata and image).
- **Scale:** roughly 80 calls and around 1,600 `git` spawns per build. This is an estimate from the call sites, not a counted figure.

### Before the fix

```mermaid
flowchart TD
  home["Home page<br/>1 call"] --> gs
  pages["20 skill pages<br/>2 calls per page"] --> gs
  cards["20 social cards<br/>2 calls per card"] --> gs
  gs["getSkills() in apps/web/src/lib/skills.ts<br/>not memoized: every call rebuilds all 20 skills"]
  gs -->|for each of 20 skills| files["Skill files on disk<br/>SKILL.md, rules and references"]
  gs -->|for each of 20 skills| git["git log --diff-filter=A --follow<br/>1 blocking process per skill<br/>about 1,600 per build (estimate)"]
  style git stroke:#d33,stroke-width:2px
```

Prerendering one skill page cost two `getSkills()` calls and 40 `git` processes:

```mermaid
sequenceDiagram
  participant W as Prerender worker
  participant R as Skill page route
  participant G as getSkills()
  participant P as git process
  W->>R: prerender /skills/commit
  R->>G: generateMetadata: getSkills()
  loop 20 times, once per skill
    G->>P: git log --follow SKILL.md
    P-->>G: date first added
  end
  G-->>R: all 20 skills; 1 is used
  R->>G: page: getSkills() again
  loop 20 times, once per skill
    G->>P: git log --follow SKILL.md
    P-->>G: date first added
  end
  G-->>R: all 20 skills; 1 is used
  R-->>W: static HTML
```

The social card for the same skill then made the same two calls, and all 20 skills repeated this one after another on a single worker.

## Evidence

| Build | Workers | Static page generation |
| --- | --- | --- |
| Local, real `git` | 11 | 73s |
| Local, `git` replaced by a stub that exits immediately | 11 | 7.0s |
| Local, forced `pnpm build` (second run, real `git`) | 11 | 85s |
| Slow deployment (no cache), 29 pages | 1 | 101s |
| Earlier production build, Turbo cache miss (commit `c336b86`) | 1 | 53s |
| Earlier preview build, Turbo cache miss (commit `6dd055c`) | 1 | 48s |
| Earlier production build, 4-page site (commit `2001cf4`) | 1 | 188ms |
| Local, forced build after the fix, 29 pages | 11 | 1.1s |
| Local, forced build after the fix and the merge of `main`, 50 pages | 13 | 1.4s |
| #255 preview on Vercel, Turbo cache miss (commit `36e2630`), 50 pages | 1 | 4.4s |
| Production after the merge, Turbo cache miss (commit `96bbbba`), 50 pages | 1 | 4.6s |

- **Not new to the slow deployment:** the two earlier cache-miss builds of the 29-page site already spent about 50s in page generation.
- **Fast deployments:** the 4-page build predates the skill pages. The other 15–25s deployments were not opened and are assumed to be Turbo remote cache hits.
- **Stub versus fix:** the stubbed run still started and failed a process for every call, which is why the real fix is faster than 7.0s.

## Contributing factors

- **Redeploy without cache:** it forced Turbo to bypass its remote cache and added a full dependency install. On a cache hit the slow step never runs, which is why the cost went unnoticed.
- **Single worker:** the build machine has 2 cores and Next.js used 1 worker, so the blocking spawns ran strictly one after another.

## Not explained

- **The doubling from about 50s to 101s:** the slow deployment ran the same site on the same machine size as the earlier cache-miss builds. There is no evidence for the cause; a slower build machine is possible but unverified.

## Fix

Each skill's `added` date moved into the catalog, and the catalog became its own package that both the site and the validator import.

```mermaid
flowchart TD
  subgraph catalogpkg["packages/catalog (@repo/catalog), new package"]
    cat["catalog.ts<br/>collections: 5 collections, 20 skills<br/>each skill carries its added date<br/>goals, audiences, origins"]
  end
  subgraph validatorpkg["scripts/validate-skills"]
    val["Validator (main.ts)<br/>imports @repo/catalog"]
  end
  subgraph webpkg["apps/web"]
    site["Directory site<br/>imports @repo/catalog<br/>starts no git process"]
  end
  cat --> val
  cat --> site
  val -->|checks| skills["Skill files: plugins/*/skills/*/SKILL.md<br/>unchanged"]
  site -->|reads at build time| skills
```

```text
skills/
├── apps/
│   └── web/                     @repo/web, same location
│       └── src/lib/skills.ts    no git; reads added from the catalog
├── packages/                    new workspace glob
│   └── catalog/                 @repo/catalog, new package
│       └── src/catalog.ts       collections (with added), goals, audiences, origins
└── scripts/
    └── validate-skills/         @repo/validate-skills
        └── src/                 main.ts, main.test.ts (catalog.ts moved out)
```

- **Catalog package:** `catalog.ts` moved from `scripts/validate-skills/src/` to `packages/catalog/src/`.
- **Added dates:** each skill entry is a name plus its `added` date, written as `YYYY-MM-DD` and backfilled once from `git` history. The validator rejects any other format.
- **Loader:** `firstAdded()` and the `child_process` import left `apps/web/src/lib/skills.ts`.
- **Sort order:** dates are day-precision, so skills added on the same day tie in the "Newest" sort and fall back to featured order.
- **Unchanged:** nothing under `plugins/`, `mods/` or `xcode-skills/` moved, so installs from the marketplaces are unaffected.

`getSkills()` is still called twice per page and re-reads the skill files each time. That cost is small enough to leave alone.

## Separate observation

Every non-cached build spends 44–49s after going live creating a build cache of roughly 312 MB. This does not delay the deployment going live, and its contents have not been examined.

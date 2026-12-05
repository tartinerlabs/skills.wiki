# How it works

How the skills in this repository get from a `SKILL.md` file to the [directory site](https://github.com/tartinerlabs/skills/tree/main/apps/web), and what checks them on the way.

## The parts

Three packages do the work, and they share one data file.

```mermaid
flowchart TD
  subgraph catalogpkg["packages/catalog (@repo/catalog)"]
    cat["catalog.ts<br/>which skills ship, and when each was added<br/>allowed goals, audiences and origins"]
  end
  subgraph validatorpkg["scripts/validate-skills (@repo/validate-skills)"]
    val["Validator<br/>checks skills, collections and manifests"]
  end
  subgraph webpkg["apps/web (@repo/web)"]
    site["Directory site<br/>one page and social card per skill"]
  end
  cat --> val
  cat --> site
  val -->|checks| skills["Skill files<br/>plugins/&lt;collection&gt;/skills/&lt;name&gt;/SKILL.md"]
  site -->|reads at build time| skills
```

| Part | Where | What it does |
| --- | --- | --- |
| Skill files | `plugins/<collection>/skills/<name>/` | The product: `SKILL.md` with frontmatter, plus optional `rules/` and `references/` |
| Catalog | `packages/catalog/src/catalog.ts` | Plain data, no logic: the list of shipped skills and the values their site metadata may take |
| Validator | `scripts/validate-skills/` | Fails the build when a skill, collection or manifest breaks a rule |
| Directory site | `apps/web/` | Next.js site that lists the skills, built from the two sources above |

## The catalog

The catalog is the source of truth for which skills exist. It holds:

- **`collections`:** the five collections (`workflow`, `quality`, `security`, `tooling`, `design`) and the skills in each. Every skill entry is a name and the day it was added, as `YYYY-MM-DD`.
- **`goals` and `audiences`:** the allowed values for a skill's `metadata.goal` and `metadata.audience`.
- **`origins`:** who wrote a skill, `official` or `community`, for the site's badge.

The validator and the site both import it, so the site can only list a skill the validator has checked, and can only filter on values the validator allows.

## What the validator checks

`pnpm validate` runs the validator over the whole repository. From the catalog it checks that:

- **Membership:** every skill directory is listed in exactly one collection, and every listed skill exists.
- **Dates:** each skill's `added` value is a `YYYY-MM-DD` date.
- **Site metadata:** each skill's `goal` and `audience` use allowed values.

It also checks the skill files and plugin manifests themselves, such as required frontmatter, referenced files that don't exist, and symlinks inside a plugin.

## How the site is built

The site is prerendered: every page is generated at build time from files in the repository, and the skill files are not part of the deployed server.

```mermaid
sequenceDiagram
  participant N as next build
  participant R as Route
  participant G as getSkills()
  participant C as Catalog
  participant F as Skill files
  N->>R: prerender a page
  R->>G: getSkills()
  G->>C: which skills ship, and their added dates
  loop each listed skill
    G->>F: read SKILL.md, rules and references
    F-->>G: frontmatter and body
  end
  G-->>R: the skills, ready to render
  R-->>N: static HTML
```

- **Routes come from the catalog.** The home page, one page per skill, one social card per skill, a Markdown version of each skill page, `sitemap.xml` and `llms.txt` are all generated from the `collections` table.
- **Content comes from the skill files.** `getSkills()` in `apps/web/src/lib/skills.ts` reads each listed `SKILL.md` and takes the title, description, goal and audience from its frontmatter.
- **Dates come from the catalog.** The directory's "Newest" sort uses each skill's `added` date. Skills added on the same day keep the featured order.
- **Nothing shells out.** The build reads files and imports data; it starts no other process.
- **Live numbers load in the browser.** Install counts and repository stats come from `/api/metrics`, which is cached, so the prerendered pages never wait on them.

## Deployment

The site deploys to Vercel as a project rooted at `apps/web`, with files outside that directory included in the build so it can read `plugins/` and `packages/catalog/`. Turborepo runs the build and skips it entirely when its inputs are unchanged.

## Adding a skill

1. Create `plugins/<collection>/skills/<name>/SKILL.md` with the required frontmatter.
2. Add the skill to that collection in `packages/catalog/src/catalog.ts`, with today's date as `added`.
3. Add it to the matching grouping in `skills.sh.json`.
4. Run `pnpm check`.

[CONTRIBUTING.md](https://github.com/tartinerlabs/skills/blob/main/CONTRIBUTING.md) has the full steps.

## What does not go through any of this

The marketplaces (Claude Code, Cursor, Codex, OpenCode, skills.sh) install straight from `plugins/` and the manifests at the repository root. They do not read the catalog, the validator or the site.

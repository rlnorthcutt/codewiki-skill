# Page formats and templates

Read this before creating or updating any wiki page. All pages use Obsidian-style `[[wikilinks]]`.

## Frontmatter (all pages)

```yaml
---
title: Page Title
type: source | entity | concept | pattern | analysis
tags: [relevant, tags]
created: YYYY-MM-DD
updated: YYYY-MM-DD
verified_commit: a1b2c3d   # short SHA this page's claims were last checked against
paths: ["src/module/file.ts"]  # concrete file(s) this page describes, where applicable
sources: ["[[source page]]"]  # which source pages informed this page
status: active | deprecated   # omit if active; set to deprecated when underlying code is removed/renamed
---
```

- `verified_commit` is the anti-rot mechanism. On refresh, compare it against the current state of the paths listed. If those paths changed since that commit, re-verify the page's claims and bump `verified_commit` — whether or not the text changes.
- `paths` is what makes a page useful for navigation. Every entity/concept/pattern page should list concrete files or directories.
- Use `#` for the page title matching frontmatter `title`, then content.
- Keep pages focused — one entity/concept/pattern per page. Split if a page exceeds ~300 lines.

## Source pages (`sources/Source - {Short Title}.md`)

Sections: **Summary, Key Points, Entities Mentioned, Concepts Covered, Raw Notes**

- Summary: 3-5 sentences.
- Key Points: bulleted list of the most important facts/claims.
- Raw Notes: concrete reference back to the origin — URL, issue/PR number, document name.
- Link every entity and concept mentioned; create stubs for ones without pages yet.

## Entity pages (`entities/{Entity Name}.md`)

Sections: **Overview, Location, Details, Related Entities, Sources**

- Filename examples: `parseConfig.md`, `EventLoop.md`, `Jane Doe.md`.
- **Location** comes right after Overview and is mandatory: exact file path(s), plus line numbers if stable enough to be worth it. This is what an agent reads to jump straight to the code.
- Update whenever a refresh detects the entity's defining file(s) changed since `verified_commit`.

## Concept pages (`concepts/{Concept Name}.md`)

Sections: **Overview, How It Works, Where It Lives, Key Details, Open Questions, Sources**

- Filename examples: `Plugin Architecture.md`, `Request Lifecycle.md`.
- "Where It Lives" lists the key files/directories implementing the concept.

## Pattern pages (`patterns/{Pattern Name}.md`) — optional

Sections: **Overview, Where It's Used, How to Extend This, Deviations From Textbook Form, Related Concepts, Sources**

- Filename examples: `Dependency Injection - How We Do It.md`, `Adding a New Command.md`.
- **How to Extend This** is the payoff section — concrete, literal steps an agent could follow directly, e.g.:
  > To add a new CLI command: create a file in `src/commands/`, implement the `Command` interface, register it in `src/commands/registry.ts`.
- Use `patterns/` for the project's idiomatic conventions, as distinct from `concepts/`'s general theory. Skip the folder entirely if the project isn't opinionated enough to need the split — fold into `concepts/` instead.

## Analysis pages (`analyses/Analysis - {Topic}.md`)

Sections: **Question, Answer, Evidence, Sources Consulted**

- Created when a query produces an answer worth preserving.

## Codemap (`codemap.md`)

Dense and scannable, not narrative — the fastest path from "I need to do X" to "here's where":

```markdown
# Codemap

## Directory structure
| Path | Purpose | Key entry points | Wiki pages |
|------|---------|-------------------|------------|
| `src/core/` | Core engine — request handling and dispatch | `src/core/dispatch.ts` | [[Request Lifecycle]] |
| `src/plugins/` | Plugin system | `src/plugins/registry.ts` | [[Plugin Architecture]], [[Adding a New Plugin]] |
| `tests/` | Test suite (framework: {name}) | — | — |

## Where to look for common tasks
| Task | Start here |
|------|-----------|
| Add a new CLI command | [[Adding a New Command]] |
| Add a new config option | [[Config System]] |
| Understand the build pipeline | `{build config path}` |

## Entry points
- Main executable / server start: `{path}`
- Public API surface: `{path}`
- Test runner: `{command}`
```

## Index (`index.md`)

```markdown
# Wiki Index

## Sources
| Source | Date Added | Summary |
|--------|-----------|---------|
| [[Source - Title]] | YYYY-MM-DD | One-line summary |

## Entities
| Entity | Type | Location | Verified |
|--------|------|----------|----------|
| [[Entity Name]] | function/class/module/directive/person/... | `path` | commit |

## Concepts
| Concept | Verified |
|---------|----------|
| [[Concept Name]] | commit |

## Patterns
| Pattern | Verified |
|---------|----------|
| [[Pattern Name]] | commit |

## Analyses
| Analysis | Date | Question |
|----------|------|----------|
| [[Analysis - Topic]] | YYYY-MM-DD | The question it answers |
```

## Log (`log.md`)

Append-only:

```markdown
## [YYYY-MM-DD] operation | commit-range or title
- Description of what happened
- Pages created: [[page1]], [[page2]]
- Pages updated: [[page3]], [[page4]]
- Pages deprecated: [[page5]]
```

## State file (`.state.yml`)

Lives at `docs/wiki/.state.yml` (wiki root, not a subfolder):

```yaml
last_commit: a1b2c3d4e5f
last_run: YYYY-MM-DDTHH:MM:SSZ
schema_version: 1
```

## Glossary (`glossary.md`)

A single flat page, not a folder — one entry per term, alphabetical:

```markdown
**{Term or acronym}** — one or two sentence plain-language definition. [[Link]] to the fuller entity/concept/pattern page if one exists.
```

Add a term whenever project-specific jargon, an acronym, or an internal nickname surfaces in a page that a newcomer wouldn't know from context.

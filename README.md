# codewiki-skill

A Claude Code skill that scans a codebase and generates a self-updating knowledge wiki for it — built to be read by both human contributors and AI coding agents.

## What it does

Point Claude Code at any repo and ask it to build a wiki, and this skill will:

- Walk the codebase and produce a `docs/wiki/` folder containing entity, concept, and pattern pages, each grounded in concrete file paths.
- Build a `codemap.md` — a dense, table-based directory map answering "where do I look for X" and "where do I work to add Y" in one or two hops.
- Write an `overview.md` for humans, a `glossary.md` for project-specific jargon, and an `index.md` cataloguing everything.
- Track its own state (`.state.yml`) so re-running it later is a cheap, incremental `git diff`-based refresh instead of a full re-scan.
- Only ever read the codebase — it never writes or modifies anything outside `docs/wiki/`.

The result is documentation that stays close to the actual code, is cheap to keep current, and gives an AI agent (or a new contributor) a fast way to find and extend the right part of the codebase without re-deriving it from scratch every session.

## Install

Personal install (available in every project):

```bash
git clone https://github.com/<you>/codewiki.git
cp -r codewiki/codewiki ~/.claude/skills/codewiki
```

Project install (scoped to one repo, shared with anyone who clones it):

```bash
cp -r codewiki/codewiki /path/to/your-project/.claude/skills/codewiki
```

Either way, make sure `SKILL.md` ends up directly at `.claude/skills/codewiki/SKILL.md` (not nested an extra level deep), then start a new Claude Code session.

## Usage

In a Claude Code session inside the target repo:

```
Build a codebase wiki for this project
```

or, on a later run:

```
Refresh the codewiki
```

Claude will bootstrap `docs/wiki/` on first run, and do an incremental refresh (scoped to what's changed since the last run) on subsequent ones. See `codewiki/SKILL.md` for the full workflow definitions and `codewiki/references/page-formats.md` for the exact page templates and frontmatter schema.

## What gets created

```
docs/wiki/
├── sources/       # external artifacts: RFCs, design docs, issue/PR discussions
├── entities/      # functions, classes, modules, config directives, files, people
├── concepts/      # theory: caching, plugin systems, event loops, etc.
├── patterns/      # optional — this project's idiomatic conventions
├── analyses/      # filed query results worth preserving
├── codemap.md     # directory-by-directory navigation — primary agent entry point
├── overview.md    # prose project summary — primary human entry point
├── glossary.md    # project-specific jargon and acronyms
├── index.md       # catalog of all wiki pages
├── log.md         # append-only activity log
└── .state.yml     # last commit scanned, timestamp, schema version
```

## Repo structure

```
codewiki/                    # this repo
├── README.md
└── codewiki/                # the skill itself — copy this folder into .claude/skills/
    ├── SKILL.md
    └── references/
        └── page-formats.md
```

## Design notes

- **Read-only outside `docs/wiki/`.** The skill never touches source, tests, configs, or other docs, aside from adding one optional pointer link to `docs/wiki/overview.md` in an existing README/CONTRIBUTING/CLAUDE.md/AGENTS.md during bootstrap.
- **Deprecate, don't delete.** When referenced code is removed or renamed, pages are marked `status: deprecated` rather than deleted, so history survives.
- **Built for two readers.** Every page carries a concrete `paths` field and, for patterns, a "How to Extend This" section written as literal steps — the parts that make the wiki actually useful to an agent deciding where to write code, not just a human skimming docs.

## License

MIT (or update to whatever you prefer).

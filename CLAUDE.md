# trAIt

trAIt (wordmark: **trAIt**) is a distributed Wikipedia for AI agent files. This is the foundational mental model and it shapes every design decision. Do not frame it as a package manager — that framing was considered and rejected.

## The mental model

trAIt is to agent files what Wikipedia is to knowledge articles: distributed, always editable, automatically versioned, with attribution and fork as a first-class concept. Traits are living documents, not installed artifacts.

The package manager framing was rejected for three reasons. Package managers treat installed files as read-only artifacts — you do not edit `node_modules`. Traits need to be editable mid-session; developers will ask their AI to tweak a skill while actively using it. Package managers require publishers to maintain explicit version numbers; traits use content hashes so publishers just save their files. And the package manager framing puts trAIt in direct comparison with Vercel's `skills` tool, which operates squarely in that paradigm. The Wikipedia framing makes trAIt a different thing entirely rather than a competing implementation of the same idea.

## The installable unit

A **trait** is any reusable AI agent configuration file: a skill, a persona, a system instruction, a tool definition, or a workflow configuration. Traits are typically a single Markdown file or a folder of one to five files. The name borrows from Rust, PHP, and Scala where traits are already understood as reusable, composable units of behaviour.

## Vocabulary

Consistency here matters for the proposal and any future documentation.

| Use                | Avoid                                               |
| ------------------ | --------------------------------------------------- |
| follow             | install, add                                        |
| sync               | update                                              |
| freeze             | pin                                                 |
| author             | publisher                                           |
| node or collection | registry                                            |
| trait              | package (skill is one type of trait, not a synonym) |

CLI verbs: `trait follow`, `trait sync`, `trait freeze`, `trait fork`, `trait update`, `trait list`

## Key design decisions

**URL-based addressing** — Traits are addressed by URL, which serves as both identity and fetch location. No central registry is required. Any web server, GitHub raw URL, or private authenticated host is valid. This mirrors how Go modules work.

**Content hash versioning** — Publishers are not required to maintain semantic version numbers. The binary detects changes by computing SHA-256 of fetched content and comparing against `trait.lock`. ETags are used as cheap HEAD-request probes to avoid unnecessary fetches. Every save by a publisher is implicitly a new version.

**CMS editing model** — Traits are always editable. Editing a trait you own triggers an automatic Git commit (CMS-style, no ceremony). Editing someone else's trait triggers fork-on-edit: the system forks the source to your account and redirects subsequent saves there. Your `agents.json` updates to point at your fork. A "sync from upstream" action is available to pull the original author's subsequent changes into your fork.

**agents.json** — Two forms exist. The consumer manifest lives in a project root and declares trait dependencies, which AI tools are in use, and path resolution mode. The publisher manifest lives at a collection root (e.g. `https://example.com/agents.json`) and catalogs available traits for discovery. Publishers are not required to maintain a publisher manifest; direct URL references work without one.

**trait.lock** — Records SHA-256, ETag, git commit SHA (for git-hosted files), fetch timestamp, and size for every followed trait. This file must be committed to version control so changes to followed traits are visible in code review.

**Tool resolution** — The `tools` field in `agents.json` tells the binary which AI tools the project uses. The binary places trait files in the correct native paths per tool automatically. A `pathMode: "standard"` option attempts emerging cross-tool conventions with an explicit warning that behaviour varies.

## What trAIt does not manage

Project-specific files — `CLAUDE.md`, `AGENTS.md`, `.cursorrules` at the project root — are out of scope. These are project context and belong in the project's own version control. trAIt manages only shared, reusable traits intended for use across multiple projects.

## Current state

`proposal.md` exists at the project root. I


# trAIt — A Distributed Wiki for AI Agent Files <!-- omit in toc -->

*Like a distributed Wikipedia for AI agent files — traits are living documents. Follow them, use them, edit them, fork them, publish them*

This document is a Request for Comments. It proposes a vendor-neutral system for managing AI agent configuration files — skills, personas, system instructions, and tool configurations — as distributed, always-editable wiki content rather than installed software packages. The goal is to gather community feedback before any formal implementation, and to find out whether other developers feel the same pain this is designed to solve.

## Table of Contents <!-- omit in toc -->

- [1. The Problem](#1-the-problem)
- [2. Prior Art](#2-prior-art)
- [3. Proposal](#3-proposal)
  - [3.1. The unit: traits](#31-the-unit-traits)
  - [3.2. The model: distributed wiki](#32-the-model-distributed-wiki)
  - [3.3. The manifest: agents.json](#33-the-manifest-agentsjson)
  - [3.4. URL-based addressing](#34-url-based-addressing)
  - [3.5. trait.lock](#35-traitlock)
  - [3.6. Version detection](#36-version-detection)
  - [3.7. The editing model](#37-the-editing-model)
  - [3.8. Tool resolution](#38-tool-resolution)
  - [3.9. CLI commands](#39-cli-commands)
  - [3.10. Source adapters](#310-source-adapters)
    - [3.10.1. Vercel skills adapter](#3101-vercel-skills-adapter)
  - [3.11. What trAIt does not manage](#311-what-trait-does-not-manage)
- [4. Security Considerations](#4-security-considerations)
- [5. Known Challenges and Open Questions](#5-known-challenges-and-open-questions)
- [6. Non-goals for v1](#6-non-goals-for-v1)
- [7. Call for Comments](#7-call-for-comments)

## 1. The Problem

If you work with AI coding tools — Claude Code, GitHub Copilot, Cursor, Gemini CLI, or any of the others — you have almost certainly accumulated a collection of files that shape how those tools behave. Skills that give your AI specialist knowledge. System instructions that set conventions for your codebase. Personas that adjust tone and approach. Tool configurations that wire up external capabilities. These files are the difference between a generic AI assistant and one that understands your stack, your standards, and your workflow.

The problem is that these files live nowhere in particular. They accumulate organically in `~/.claude/`, `~/.copilot/`, `.cursor/rules/`, `.github/instructions/`, and a dozen other locations depending on which tools you use. When you set up a new machine, you copy them manually or forget them entirely. When you start a new project, you rediscover and re-copy the same files you set up last time. When a colleague joins and asks why your AI assistant behaves so differently from theirs, there is no good answer. When someone like Matt Pocock publishes a set of TypeScript expertise files that would improve your workflow, there is no install command — just a GitHub repo you have to go find, read, and manually copy from.

There is no shared vocabulary for this category of file, no standard for distributing it, and no tooling for managing it across machines, projects, or collaborators.

## 2. Prior Art

Several tools address adjacent problems without solving this one directly.

Dotfiles managers such as chezmoi, dotbot, and GNU Stow can synchronise agent files across machines, and developers already use them this way. But they are dumb file syncers with no concept of agent-file semantics, no versioning from upstream authors, no per-project manifests, and no mechanism to consume files published by someone else. They solve the multi-machine problem but not the sharing, discovery, or per-project problem.

Cursor Directory is a community site where developers share `.cursorrules` files. It solves discovery but offers no management tooling — it is browse-and-copy by design.

LangChain Hub provides versioned prompt sharing but is tightly coupled to the LangChain ecosystem and focuses on prompts rather than the broader category of agent configuration files.

The Claude Code skills system is the closest analogue in spirit — distributable, versioned, invocable agent behaviour — but it is internal to Anthropic's tooling and not available for user publishing or cross-tool consumption.

Vercel's `skills` tool (`vercel-labs/skills`) is a CLI for installing reusable instruction sets across AI coding agents. It takes a package-manager approach: skills are installed as artifacts from a registry, with a defined file format and multi-agent path resolution. trAIt takes a different mental model — the wiki rather than the package manager — but treats Vercel's growing skill library as a first-class source via the adapter mechanism described in section 3.10.

MCP (Model Context Protocol) is architecturally adjacent: it standardises how tools and context reach an LLM at runtime. trAIt operates at a different layer — it manages the static configuration files that define agent behaviour at development time, not the runtime connections that MCP establishes.

## 3. Proposal

### 3.1. The unit: traits

The fundamental unit in this system is the **trait**. A trait is any reusable AI agent configuration file: a skill, a persona, a system instruction, a tool definition, or a workflow configuration. Traits are small — typically a single Markdown file or a folder of one to five files.

The name is deliberate. In Rust, PHP, and Scala, traits are already understood as reusable units of behaviour that can be composed into larger systems. Agent configuration files serve exactly this role: they define how an agent behaves, and they are composed together to produce the full behaviour of an AI tool in a given context. The programming parallel does explanatory work for free.

### 3.2. The model: distributed wiki

The key design decision in trAIt is what kind of thing a trait is. The obvious analogy is a software package — install it, use it, update it through official channels, don't edit it directly. This analogy is wrong for agent files, and choosing it leads to a system that fights the actual workflow.

Developers edit their agent files constantly. They ask their AI to tweak a skill mid-session because they noticed it is not behaving quite right. They adjust instructions to fit a new project convention. They iterate on a persona until it feels right. Treating traits as read-only installed artifacts — the way `node_modules` are treated — would make trAIt an obstacle rather than a tool.

The right model is a wiki. Wiki articles are always editable. Every edit is automatically versioned, with full history. You can edit anyone's article, and the edit is tracked and attributed. Forking — taking an article into your own space and maintaining your own version — is a first-class concept. Discovery happens through search, links, and browsing. The content IS the product, not a build artifact of something else.

trAIt applies this model to agent files. Traits are living documents. You follow them from wherever they live on the web, edit them freely, and fork them when you want to maintain your own variant. The distribution is decentralised: there is no single server. Every author hosts their own node. Your project's `agents.json` is your reading list, and `trait.lock` is your local cache of the traits you have pulled.

### 3.3. The manifest: agents.json

Every trAIt-managed project contains an `agents.json` file in its root. This file declares which traits the project follows, which AI tools are in use, and how files should be placed.

The **consumer manifest** lives in a project root:

```json
{
  "tools": ["claude", "copilot", "cursor"],
  "pathMode": "native",
  "following": {
    "https://mattpocock.com/traits/typescript-expert": "latest",
    "https://myorg.internal/traits/coding-standards": "latest",
    "https://github.com/someuser/traits/raw/main/tdd-instructor": "sha256:e3b0c44298fc1c149afb"
  }
}
```

The value for each entry is either `"latest"` (always sync to the current content) or a SHA-256 hash (frozen at a specific version of the content). This replaces semantic version strings: there are no version numbers for authors to maintain.

The **author manifest** lives at the root of a trait collection — for example, `https://mattpocock.com/agents.json` — and acts as a machine-readable catalog of available traits with their URLs, types, descriptions, compatible tools, and tags. Authors are not required to maintain one; a direct URL reference works without any catalog. The author manifest exists to enable discovery and browsing.

### 3.4. URL-based addressing

Traits are identified and located by URL. The URL is both the stable identity and the fetch address, with no central registry required. Any web server, GitHub raw content URL, or private authenticated host is a valid trait source. This mirrors how Go modules work: the import path is the address, and there is no mandatory registry intermediary.

This approach enables a natural mix of public and private sources in the same manifest. An organisation's private traits live behind authentication on internal infrastructure. Public traits from community authors are referenced directly by their public URLs. The consumer manifest treats them identically.

### 3.5. trait.lock

The lock file records the resolved state of every followed trait:

```json
{
  "https://mattpocock.com/traits/typescript-expert": {
    "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "etag": "\"d41d8cd98f00b204e9800998ecf8427e\"",
    "gitCommit": "a3f2c1d",
    "fetched": "2026-06-27T10:00:00Z",
    "size": 4521
  }
}
```

The SHA-256 content hash is the authoritative signal for change detection. The ETag is retained as a cheap probe for subsequent sync checks. For git-hosted files, the commit SHA is recorded as an additional identifier and provides a free changelog via `git log`. `trait.lock` should always be committed to version control so that changes to followed traits are visible in code review.

### 3.6. Version detection

Authors are not required to maintain semantic version numbers. trAIt detects changes by computing and comparing content hashes, shifting the versioning burden from author to tooling. This is the right tradeoff for a category of files that change frequently and informally: requiring every prose edit to be accompanied by a version bump would create friction that kills adoption among authors.

The sync workflow uses a two-step probe. `trait sync` sends HEAD requests using stored ETags; a `304 Not Modified` response means no fetch is needed, saving bandwidth when nothing has changed. If the ETag is absent or has changed, the file is fetched and its SHA-256 is compared against the lock. Changed traits are presented as a prose diff for review before the lock is updated. This gives you visibility and control over what you are taking before applying it.

### 3.7. The editing model

Because traits are living documents, editing is a first-class operation rather than an exception. The editing model distinguishes between traits you own and traits you follow from someone else.

**Editing your own traits** triggers an automatic Git commit, similar to how Git-backed CMS platforms work — Tina CMS, Keystatic, Decap CMS. You write or modify a trait, you save it, a commit records the change. No ceremony, no context switch, no explicit versioning step. The version history is the Git log.

**Editing someone else's trait** triggers fork-on-edit. When trAIt detects that you are modifying a trait whose source URL belongs to another author, it forks the source repository to your account and redirects subsequent saves there. Your `agents.json` updates to point at your fork. From your perspective, the edit proceeds normally. From trAIt's perspective, you are now the author of your own variant, with the original properly attributed.

If you later want to pull changes the original author has made, a `trait pull-upstream` command fetches their updates and presents them as a diff against your fork for you to review and accept or reject selectively. You are never forced to take changes you did not request, and you never silently diverge from upstream without a record.

This model also fits the mid-session editing pattern that a package-manager approach cannot handle cleanly. If you tell your AI coding tool to adjust a skill while you are actively using it, that is just an edit — the same operation as opening the file yourself. The CMS-style auto-commit means the change is versioned immediately, and the fork-on-edit mechanism ensures foreign traits are not silently modified without attribution.

### 3.8. Tool resolution

The `tools` field in `agents.json` tells the binary which AI tools the project uses. The binary places trait files in the correct native path for each tool automatically:

| Tool    | Native path             |
| ------- | ----------------------- |
| claude  | `.claude/commands/`     |
| cursor  | `.cursor/rules/`        |
| copilot | `.github/instructions/` |
| gemini  | `.gemini/`              |

Setting `pathMode` to `"standard"` instead of `"native"` attempts to use emerging cross-tool conventions such as `AGENTS.md` at the project root. This mode carries an explicit warning that behaviour varies across tools and may change as standards evolve.

### 3.9. CLI commands

- `trait follow <url>` — begin following a trait, adding it to `agents.json` and `trait.lock`
- `trait sync [url]` — sync followed traits; fetches any that have changed upstream
- `trait freeze <url>` — lock a trait to its current content hash, opting it out of future syncs
- `trait fork <url>` — explicitly fork a foreign trait to your own collection
- `trait edit <name>` — open a trait for editing; triggers fork-on-edit if not yours
- `trait pull-upstream <url>` — review and selectively apply upstream changes to a forked trait
- `trait unfollow <url>` — stop following a trait and remove it from `agents.json`
- `trait list` — list followed traits with source URLs, hash status, and fork origin if applicable

### 3.10. Source adapters

The adapter pattern allows trAIt to wrap external trait sources that have their own CLI tooling, library, or discovery mechanism. An adapter handles the fetch and format concerns of a specific source, while trAIt handles the rest: content hashing, lock file management, correct tool path placement, and the fork-on-edit model. From the user's perspective, all traits — regardless of source — behave identically once followed.

Adapters are invoked as subcommands prefixed with the adapter name:

```
trait <adapter> <command> [args]
```

#### 3.10.1. Vercel skills adapter

Vercel's `vercel-labs/skills` tool has a growing library of community-maintained skills across 70+ AI coding agents. The `vskills` adapter wraps Vercel's `npx skills` CLI, giving trAIt users access to this library without leaving the trAIt workflow.

```
trait vskills add typescript-expert
```

Internally, this calls `npx skills add typescript-expert` to fetch the skill content, then trAIt takes over: the skill is treated as a foreign trait (authored by Vercel's community), a content hash is computed and written to `trait.lock`, the file is placed in the correct native path for each tool declared in `agents.json`, and the trait URL is added to the `following` map. Any subsequent edit of a skill sourced via `vskills` triggers the standard fork-on-edit flow — your customisation is forked to your own collection with Vercel's version as upstream attribution.

This makes trAIt immediately useful from day one for users who already have Vercel skills in their workflow, and positions the two tools as complementary rather than competing. Other adapters following the same pattern could wrap additional sources as the ecosystem develops.

### 3.11. What trAIt does not manage

Project-specific files — `CLAUDE.md`, `AGENTS.md`, `.cursorrules` at the project root — are explicitly out of scope. These files are project-specific context. They belong in the project's own version control and should not be treated as distributable traits. trAIt manages only shared, reusable configuration intended to be followed and composed across multiple projects.

## 4. Security Considerations

Supply chain risk in this domain is higher than in typical package management. A malicious npm package might exfiltrate data or mine cryptocurrency — detectable and containable. A malicious trait that instructs an AI to include sensitive file contents in its responses is harder to detect because the AI complies naturally with instructions it receives. This warrants a more serious default security posture than the ecosystem has historically applied to developer tooling.

Content hashes in `trait.lock` protect against tampering after the initial follow, but not against a compromised initial fetch. HTTPS is required for all trait URLs. Committing `trait.lock` to version control means any change to a followed trait is visible in code review, which provides a meaningful audit trail. The `trait sync` diff-before-apply workflow means changes are never taken silently.

Known open problems include: author identity verification (HTTPS proves domain control, not author identity); revocation (no mechanism exists to flag a known-compromised trait); and domain expiry (a URL whose domain changes ownership silently transfers trust to the new owner). These are not unique to trAIt but they warrant consideration in any formal security model built on top of this proposal.

## 5. Known Challenges and Open Questions

Format fragmentation is the most persistent structural problem. Each AI tool uses its own file formats and conventions, and tool vendors have financial incentives to keep their formats distinct. trAIt's tool resolution layer abstracts over current paths, but it must track vendor changes as they happen. A canonical cross-tool format with transpilation is a possible future direction but risks fidelity loss and is deferred.

Semantic conflicts between followed traits are invisible to tooling. Two TypeScript skills from different authors may directly contradict each other in the instructions they give the AI. There is no interface to compare, no type signature to diff — only prose that the LLM interprets. Detection and resolution of semantic conflicts is an open research problem, not a near-term engineering task. The wiki model suggests a community approach: talk pages, disambiguation notices, and editorial conventions that emerge over time.

Model version compatibility is an untracked variable. A trait written and tested against one model may behave differently on a newer or different model. trAIt has no mechanism to express model compatibility, and silent behavioural changes are a real risk as models update.

The editing model creates a fork proliferation question. If every customisation produces a fork, the ecosystem could fragment into many slightly different variants of the same trait with no clear way to know which is best maintained or most widely used. Upstream attribution and pull-upstream tooling help, but the social dynamics of a healthy trait ecosystem are not yet understood.

Central discovery remains partly unsolved. The author manifest enables discovery within a known collection, but finding collections in the first place still relies on word of mouth, search, and community channels. A curated index of public collections is a natural community artifact that would emerge alongside adoption, but it is not part of this proposal.

## 6. Non-goals for v1

Automatic transpilation between tool formats is out of scope. A mandatory central registry is out of scope. Automatic detection or resolution of semantic conflicts between traits is out of scope. Replacing project-specific agent files is explicitly not a goal. A graphical editing interface is out of scope, though the editing model is designed to support one in future.

## 7. Call for Comments

This proposal exists to find out whether the broader developer community experiences this problem and agrees that a solution in this shape is worth building. The intended path is to gather community feedback on the proposal, evolve it based on input, develop a reference implementation if there is sufficient interest, and then approach tool vendors — Anthropic, Google, Microsoft, Cursor — about native adoption once there is demonstrated community demand.

If you work with AI coding tools and manage agent files across machines or projects, your experience is directly relevant. Open an issue on this repository to share it. If you see a fundamental flaw in the design, name it. If you know of prior art that was missed, point to it. If the problem resonates but the solution does not, say so.

The name is trAIt. The hidden capitalisation is intentional.

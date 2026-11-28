# Archon as Isengard's engine?

Evaluation of [coleam00/Archon](https://github.com/coleam00/Archon) against the Isengard MVP map (#1). Researched 2026-11-28 against Archon v0.17.1 (released 2026-11-27): its README, `.archon/direction.md` and the docs in `packages/docs-web`. Archon moves fast; re-check before relying on details.

## Short answer

**Don't build Isengard on Archon. Keep the #5 decision** (each AI step is a Claude Managed Agents session behind a `StepRunner` seam, Isengard owns the workflow state). Treat Archon as:

1. **A competitor** to add next to Warp in #2. Its bundled `sdlc` pack is "issue in, merged PR out", which is Isengard's core promise, self-hosted.
2. **A reference design** to borrow from (MIT, so code can be reused with the copyright notice).
3. Optionally, **a tool to build Isengard with** until Isengard's own bootstrap version (#13) can take over.

The deciding reason: Archon is single-tenant and self-hosted by design and says so in its direction document. Isengard is a hosted product for many teams.

## What Archon is

A self-hosted engine (Bun + TypeScript, SQLite or Postgres) that runs workflows written as YAML graphs in a repo's `.archon/workflows/`. A node is an agent prompt, a bash command, a script, a loop, a wait for a person, or a child workflow. It runs Claude Code, Codex and Pi through their own CLIs/SDKs, each run in its own git worktree (container isolation optional). It ships a CLI, a web console with an attention queue, Slack/Telegram/Discord/GitHub adapters, triggers and schedules, a GitHub App mode, an event log, transcripts and cost per run. Its `sdlc` pack runs intake, a build queue (plan, implement, review, fix, wait for CI) and a merge queue.

## Health

| | |
|---|---|
| License | **MIT** (Copyright Cole Medin). Commercial use, forking and embedding are allowed. |
| Activity | Very active: v0.17.1 on 2026-11-27; README reports 524 PRs merged 1 to 19 Oct 2026, 363 of them by Archon runs. Main maintainers Rasmus Widing and Cole Medin. |
| Stability | Pre-1.0 and fast-moving. Bundled workflows are explicitly "reference implementations, not a stability contract". The visual workflow builder is called "an experiment". |
| Telemetry | Anonymous usage events on by default (documented, can be turned off). |

## Coverage against the Isengard plan

| Isengard need | Archon | Notes |
|---|---|---|
| Run AI agent steps on a real repo | **Yes** | Claude Code / Codex / Pi, worktree per run. Strongest part. |
| GitHub branches, PRs, merges, CI wait | **Yes** | Forge plugin, GitHub App mode with installation tokens (#7 also chose a GitHub App). |
| Human approval gates | **Yes** | `wait:` nodes and the attention queue. |
| Cost per run | **Yes** | Per run, stored in its own database. |
| Hosted, many teams, one install click (#7) | **No** | "Single-tenant per install... Not multi-tenant... Not a hosted service." PRs adding multi-tenancy or billing are declined by policy. |
| Team's own Anthropic API key (#6) | Partly | API key supported, but one credential per vendor per install, so per team means per install. |
| Hosted sandbox per step (#5) | No | Agents run as processes on the Archon host. Isengard would have to host and secure that compute per customer. |
| Six step types, owners AI/human/automatic, rejection to nearest earlier step, Blocked state, budgets (#4, #6) | Would have to be written | Expressible in YAML with effort, but these rules are Isengard's model, not Archon's. |
| Specs and child items inside Isengard only (#4) | No | Archon keeps runs and items in its own store; Isengard's work items would live in two places. |
| Repo scan that suggests a workflow (#8) | No | Archon assumes a person writes the YAML. |
| Visual workflow screen (#9), per-step stats (#10) | Partly | Console renders DAGs and pack-declared metrics, but it is Archon's UI, not Isengard's. |
| Accounts, roles, pricing | No | Out of scope for Archon by policy. |

## The two ways Archon could be used, and why not

**A. One Archon install per customer team, Isengard on top.** Isengard becomes a control plane that provisions a container running Archon per team, generates YAML from the repo scan, and reads Archon's API for state and stats. This works, but: every team costs a long-running container even when idle; Isengard's own state (work items, steps, budgets, rejections) has to be kept in sync with Archon's runs; and Archon's frequent breaking changes land on every customer at once. It also gives up the #5 choice of Anthropic-hosted sandboxes, so Isengard owns agent security.

**B. Fork Archon and add multi-tenancy.** Turns Isengard into maintaining a large, fast-moving codebase against upstream's stated direction. Not worth it for an MVP.

The part Archon saves (calling an agent, a worktree, a GitHub token) is already small with Managed Agents. The part that makes Isengard Isengard (#4, #6, #8, #9, #10, accounts) is what Archon doesn't do.

## What to borrow

- **Attention item**: a paused run shows one item with what it is, why it matters, a recommendation and choices. Good shape for Isengard's approval gates and Blocked items.
- **Wait node with a typed answer form** (approve/reject) as the gate primitive.
- **Worktree per run** and **GitHub App token refresh inside the run**, for the second `StepRunner` adapter (Agent SDK in a sandbox).
- **Cost per run including child runs**, and the event log plus transcript per run, for #10.
- **Merge queue gate**: merge only when review verdict and CI at the head commit are green and the base branch is not red. Useful for the Merge step.

## Alternatives compared

| Option | Role it could play | Fit |
|---|---|---|
| **Claude Managed Agents** (current #5 choice) | Runs one AI step in a hosted sandbox | Best fit: hosted, per-session budgets and usage, no compute to run. |
| **Claude Agent SDK in E2B/Daytona** (#5 second adapter) | Same, self-hosted harness | Fallback; Archon is a good reference here. |
| **Archon** | Whole workflow engine | Single-tenant; see above. |
| **Durable workflow engine (Temporal, Inngest)** | Runs Isengard's step state machine reliably (waits of hours, retries) | Worth deciding in the "Tech stack" item on #1; generic, multi-tenant friendly. |
| **n8n** | Generic graph automation | Wrong level: no repo, agent or PR model. Inspiration for the graph editor only (#3 already says "n8n-like"). |
| **Warp Factories** | Hosted competitor | Not usable as an engine; competitor only (#2). |

## Optional: use Archon to build Isengard now

Until #13 (bootstrap) works, Avner could run Archon locally on the Isengard repo with its `sdlc` pack to turn tickets into PRs. It costs one install and a Claude login, and it would show first hand what Isengard should do better. It does not commit the product to Archon.

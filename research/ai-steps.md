# How AI steps run: agents and where code executes

Research for issue #5. Researched 2026-11-28 against official docs (links inline). Prices change; re-check before committing to numbers.

## Question

For an Isengard workflow step run by AI (task breakdown, code, test, review), **which agent harness** runs it, and **where does the code execute**? Compare capability, cost, isolation, integration effort, and how each exposes token/cost usage (needed for per-step stats).

Two independent axes:

1. **Harness**: the agent loop + tools (who decides "read file, run tests, edit, commit").
2. **Execution location**: where the repo is checked out and shell commands run.

Some products bundle both (Claude Managed Agents, Codex cloud, claude-code-action on GitHub runners).

---

## 1. Harness options

| Option | What it is | Model choice | Usage / cost exposure | Integration effort |
|---|---|---|---|---|
| **Claude Managed Agents** (beta) | Anthropic hosts the agent loop *and* a per-session sandbox. You create a versioned Agent config once, then a Session per run. | Claude only | Authoritative: `session.usage` with tokens, `list_cost` (cents), `active_seconds`; per-request `model_usage` on `span.model_request_end` events; hard dollar **session budgets** | Low: REST/SDK calls + event stream. No sandbox infra. |
| **Claude Agent SDK** (TS/Python) | Claude Code packaged as a library; spawns the `claude` CLI as a subprocess with built-in Read/Write/Edit/Bash/Grep, hooks, permissions, subagents, MCP. You host it. | Claude (API, Bedrock, Vertex, Foundry) | Client-side estimate: `total_cost_usd`, per-model `modelUsage` (`costUSD`, input/output/cache tokens) on the result message; per-step usage on assistant messages (dedupe by message id) | Medium: you supply container, sandbox, session storage, secrets. |
| **Claude Code headless** (`claude -p --output-format json`) | Same harness as the SDK, driven as a CLI subprocess from any language | Claude | Same result fields as SDK (JSON) | Medium (same hosting work as SDK) |
| **claude-code-action** (GitHub Action) | Agent SDK running on a GitHub Actions runner, triggered by `@claude` or a `prompt` input | Claude (API key, OIDC/WIF, Bedrock/Vertex/Foundry) | Run log only out of the box; no structured usage output documented | Low to set up per repo, but control/telemetry live in the user's CI |
| **OpenAI Codex** (`codex exec`, Codex SDK, `openai/codex-action`) | OpenAI's coding agent CLI; `exec` is non-interactive; SDKs (TS, Python) drive it; built-in sandbox modes `read-only` / `workspace-write` / `danger-full-access` | OpenAI models | **Tokens only**: `turn.completed.usage` = `input_tokens`, `cached_input_tokens`, `output_tokens`, `reasoning_output_tokens`. No USD; Isengard must price it | Medium (same hosting work as SDK) |
| **OpenHands SDK** (example of model-agnostic OSS agents) | Open-source agent SDK, LiteLLM model naming (`provider/model`) | Any (via LiteLLM) | `accumulated_cost` (USD, from provider header / LiteLLM price table), `accumulated_token_usage`, per-call lists; `max_budget_per_run` | Medium-high; quality varies by model |
| **Raw Messages API + own tool loop** | Build the harness yourself | Any provider | Exact per-request `usage` | High; reinventing Claude Code / Codex |
| **Bring-your-own-agent (BYOA)** | Customer runs whatever agent; Isengard just hands it a task + branch and waits for a PR | Customer's | Whatever the agent self-reports (needs a contract) | Low for Isengard if the contract is "push a branch / open a PR and POST usage back" |

### Notes on capability

- **Claude Agent SDK / Claude Code** is the most complete coding harness to embed: built-in file/bash tools, permissions (allow/deny/ask per tool or command), hooks at lifecycle points (natural place for Isengard approval gates and telemetry), subagents, sessions with resume/fork, `maxTurns` and `maxBudgetUsd` caps. [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/), [Hosting](https://code.claude.com/docs/en/agent-sdk/hosting)
- **Managed Agents** gives the same class of agent (bash, file ops, MCP, skills) with Anthropic running the loop. Relevant built-ins for Isengard:
  - `github_repository` session resource clones the repo; the GitHub token **never enters the container** (an Anthropic-side git proxy injects it). Opening PRs needs the GitHub MCP server with a vault credential.
  - Permission policies `always_allow` / `always_ask` / `auto`; `always_ask` pauses the session until a `user.tool_confirmation`, which maps directly onto Isengard human-approval gates.
  - Agents are versioned objects; sessions pin a version. This maps onto "workflow step config" and lets stats compare step versions.
  - Self-hosted sandbox option (`config.type: "self_hosted"`): loop stays at Anthropic, tools run on the customer's infra via an outbound-polling worker.
  - Caveats: **beta**; Claude-only; **not ZDR or HIPAA eligible** (except self-hosted Managed Agents); transcripts persist until deleted. [Overview](https://platform.claude.com/docs/en/managed-agents/overview)
- **Codex** is a credible second harness, especially for teams on OpenAI. `codex exec --json` streams JSONL events (`thread.started`, `turn.*`, `item.*`), and the Codex SDK (TS `@openai/codex-sdk`, Python `openai-codex`) wraps it with `startThread()/run()`. The Codex docs warn against exposing `CODEX_API_KEY` to repository-controlled code in CI. [Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode.md), [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk.md)
- **Licensing constraint (important for a SaaS):** "Unless previously approved, Anthropic does not allow third party developers to offer claude.ai login or rate limits for their products, including agents built on the Claude Agent SDK." Isengard must use **API keys** (its own or the customer's BYOK), not users' Claude subscriptions. Product branding may not say "Claude Code". [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/)

---

## 2. Where the code runs

| Location | Isolation | Cost (approx. 2 vCPU / 4 GiB for one hour) | Startup / limits | Effort |
|---|---|---|---|---|
| **Managed Agents cloud sandbox** | Anthropic-managed per-session container; `limited` networking with `allowed_hosts` allowlist | **$0.08 per session-hour**, only while `running` (idle waiting on approvals is free) | Repo cache speeds later sessions | Lowest |
| **E2B** | Hosted sandbox (isolation tech not stated on pricing page) | 2 vCPU $0.000028/s + 4 GiB $0.000018/s = **~$0.17/h**; Pro plan $150/mo | Hobby: 1 h sessions, 10 concurrent; Pro: 24 h, 100 concurrent | Low-medium |
| **Daytona** | Hosted sandbox (isolation tech not stated); BYOC on Enterprise | $0.0504/vCPU-h + $0.0162/GiB-h = **~$0.17/h**; $200 free credit | Claims <90 ms sandbox creation | Low-medium |
| **Modal Sandboxes** | Hosted sandbox | $0.00003942/physical-core-s (=2 vCPU) + $0.00000667/GiB-s = **~$0.24/h** (sandboxes cost ~3x Modal functions); Starter $0 + $30/mo credit | Anthropic's hosting cookbook ships a Modal example | Low-medium |
| **Own containers** (Docker/K8s, gVisor or Firecracker for hardening) | Docker = setup-dependent; gVisor / Firecracker = strong (per Anthropic secure-deployment guide) | Raw cloud compute; Anthropic says a minimal container is ~$0.05/h | Anthropic suggests 1 GiB RAM, 5 GiB disk, 1 CPU per agent as a starting floor | High (ops, egress proxy, multi-tenant isolation) |
| **GitHub Actions runners** (customer's) | Fresh VM per job on GitHub-hosted runners (2 vCPU / 8 GB / 14 GB SSD) | $0.006/min = **$0.36/h** for Linux 2-core, billed to the **customer's** GitHub account | Repo already checked out; secrets in repo settings; fork PRs get no secrets | Low for Isengard, but telemetry and control are indirect |
| **Managed Agents self-hosted sandbox** | Customer's infra; outbound-only worker polls Anthropic | Customer's compute + tokens (contact Anthropic for self-hosted service pricing) | For compliance / data residency | Medium for customer |
| **User's machine** (local CLI / Remote Control style) | None beyond the user's own setup | Free compute | Good for dogfooding and power users; not a default for a SaaS | Low for a dev, poor for a team product |

Sources: [Managed Agents pricing](https://platform.claude.com/docs/en/about-claude/pricing.md), [E2B pricing](https://e2b.dev/pricing), [Daytona pricing](https://www.daytona.io/pricing), [Modal pricing](https://modal.com/pricing), [GitHub Actions runner pricing](https://docs.github.com/en/billing/reference/actions-runner-pricing), [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners), [Agent SDK secure deployment](https://code.claude.com/docs/en/agent-sdk/secure-deployment).

### Compute is not the cost driver

Anthropic's hosting guide: "Anthropic token cost typically dominates container infrastructure cost by an order of magnitude or more. A minimally provisioned container runs roughly $0.05 per hour, while a single long agent session can spend dollars in tokens." Anthropic's own worked example: a 1-hour Opus 5.5 coding session with 50K input / 15K output tokens costs $0.20 + $0.30 tokens + $0.08 runtime = $0.58 (less with caching). Compute choice should be driven by isolation and integration effort, not price. [Hosting](https://code.claude.com/docs/en/agent-sdk/hosting), [Pricing](https://platform.claude.com/docs/en/about-claude/pricing.md)

Current Claude list prices (per MTok, input/output): Opus 5.5 $4/$20, Sonnet 5.5 $2/$10, Haiku 5.5 $0.10/$0.50 (prompts up to 100K). Cache reads on Opus/Sonnet 5.5 are 0.05x input. [Pricing](https://platform.claude.com/docs/en/about-claude/pricing.md)

### Isolation notes (agent runs untrusted repo content)

The agent processes repo files, issues and PR text, so prompt injection is a real threat. Anthropic recommends: run the agent inside the boundary, keep credentials **outside** it via a proxy that injects them, restrict egress to an allowlist, and use gVisor/VMs for multi-tenant. Multi-tenant hosts must also disable settings/memory loading (`settingSources: []`, `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`, per-tenant `CLAUDE_CONFIG_DIR` and `cwd`). Managed Agents does the credential-outside-sandbox part for git out of the box. [Secure deployment](https://code.claude.com/docs/en/agent-sdk/secure-deployment), [Hosting: multi-tenant isolation](https://code.claude.com/docs/en/agent-sdk/hosting)

---

## 3. Token / cost telemetry per option (for Isengard stats)

| Option | Tokens | USD | Authoritative? | Per-step attribution |
|---|---|---|---|---|
| Managed Agents | `session.usage` totals + `span.model_request_end.model_usage` (input, output, cache read/write) | `usage.list_cost` (cents, list price) | Platform-computed at list price (negotiated discounts not reflected) | One session per Isengard step gives a clean per-step figure; plus `active_seconds` for runtime |
| Agent SDK / headless | result `usage`, `modelUsage` per model; per-step on assistant messages (dedupe by id; per-step `output_tokens` is a placeholder, read output from the result) | `total_cost_usd`, `modelUsage[].costUSD` | **Client-side estimate** from a bundled price table; Anthropic says don't bill from it. Reconcile with the [Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api) | One `query()` per step; `usage` excludes subagents, `total_cost_usd`/`modelUsage` include them |
| claude-code-action | Not exposed as structured output in docs | No | n/a | Weak; would need OTEL export or wrapping |
| Codex | `turn.completed.usage` incl. `reasoning_output_tokens` | No | Tokens from API | Isengard prices tokens with its own OpenAI price table |
| OpenHands | `accumulated_token_usage` | `accumulated_cost` | Provider header if present, else LiteLLM price table | Per conversation |
| BYOA | Whatever the agent reports | Maybe | Untrusted | Needs a reporting contract |

Sources: [Agent SDK cost tracking](https://code.claude.com/docs/en/agent-sdk/cost-tracking), [Codex non-interactive](https://learn.chatgpt.com/docs/non-interactive-mode.md), [OpenHands metrics](https://docs.openhands.dev/sdk/guides/metrics), Managed Agents events/sessions docs ([observability](https://platform.claude.com/docs/en/managed-agents/observability.md), [budgets](https://platform.claude.com/docs/en/managed-agents/budgets)).

Cross-cutting: the Claude Agent SDK also exports OpenTelemetry metrics/traces (`CLAUDE_CODE_ENABLE_TELEMETRY=1`), useful for tool-level timing stats regardless of where it runs. [Hosting: observability](https://code.claude.com/docs/en/agent-sdk/hosting)

---

## 4. Recommendation for the MVP

**Default: Claude Managed Agents (cloud environment), one session per AI step, behind an Isengard `StepRunner` interface.**

Why:

1. **Least infra to build.** No sandbox fleet, no session storage, no egress proxy. The MVP can focus on the workflow engine, gates and stats.
2. **Secure by default for git.** `github_repository` resource clones the repo, and the GitHub token stays outside the container (git proxy). Credentials for other services go in vaults.
3. **Approval gates map 1:1.** `always_ask` permission policy pauses for `user.tool_confirmation`; step-level gates are just "don't start the next session until approved".
4. **Best cost data for stats.** Platform-computed `list_cost`, per-request `model_usage`, `active_seconds`, and hard **session budgets** (cap a step's spend). Idle time waiting for a human is not billed.
5. **Versioned agent configs** map to versioned step configs, which is exactly what "tune the workflow from stats" needs.
6. **Cheap compute**: $0.08/session-hour vs ~$0.17-0.36/h elsewhere (and compute is minor anyway).

Risks and mitigations:

- **Beta API** and **Claude-only**: keep it behind `StepRunner` (inputs: repo, branch, task, step config, budget; outputs: branch/PR, logs, `StepUsage {tokens, usd, seconds, model}`).
- **Not ZDR/HIPAA eligible**: offer the Managed Agents `self_hosted` sandbox or the adapter below for customers who need it.
- **Auth**: Isengard must use API keys (own key with metered pass-through, or customer BYOK); Claude subscription login is not allowed for third-party products.

**Second adapter (post-MVP, or MVP fallback if Managed Agents beta blocks us): Claude Agent SDK (TypeScript) in an ephemeral hosted sandbox (E2B or Daytona; Modal also fine).** Same harness quality, works on Bedrock/Vertex/Foundry, and the same sandbox can run **Codex** (`codex exec --json`) for OpenAI-preferring teams. Cost: build session storage, egress proxy, and price-table reconciliation (SDK cost is an estimate).

**Later options:**

- **GitHub Actions runner mode** (claude-code-action or codex-action in the customer's repo) for teams that want code to never leave their CI. Isengard dispatches a workflow, waits for the PR; usage must be reported back by a wrapper step.
- **BYOA** via a small contract: Isengard creates the branch + task; agent pushes a PR and POSTs a usage record.
- **User's machine** only for dogfooding/dev, not as a product default.

### Dogfooding note

Isengard building itself fits the default: each step is a Managed Agents session on `AvnerKafri/Isengard` with a per-step budget, and the stats screen reads `session.usage`.

## Open questions for follow-up tickets

- Pricing model: does Isengard resell tokens (own key, markup) or require BYOK? Affects whether list-price `list_cost` is good enough or we reconcile against the Usage and Cost API.
- Which test/build toolchains must the sandbox pre-install (Managed Agents `packages` vs custom image in E2B/Daytona)?
- How long can a "code" step run before we split it? (Managed Agents: no hard limit stated here; E2B Pro: 24 h; GitHub Actions jobs: check limits.)

# Competitors: what existing AI software factories do

Research for issue #2. Researched 2026-11-28 from official sites and docs. Each claim links to its source. These products change fast, so anything older than a few months should be checked again before you rely on it.

**Question:** What do Warp, Devin, Factory, GitHub Copilot coding agent, and similar tools offer for (a) configurable workflows, (b) AI vs human steps, (c) repo onboarding, and (d) performance stats? Where are the gaps Isengard can own?

## TL;DR

- **Warp is no longer just a benchmark. It is a direct competitor.** Warp now sells "Factories", described as "the software factory infrastructure platform". A factory is a fleet of agents wired to the SDLC, defined as code (`factory.yaml` with a `blueprint` of stages, human `gates`, and conditional loop-backs). It includes scorers, benchmarks, and a self-improvement loop that opens PRs against the factory config. That is most of Isengard's pitch. ([warp.dev](https://www.warp.dev/), [Factories](https://www.warp.dev/factories), [factory-as-code](https://docs.warp.dev/factories/factory-as-code/))
- Everyone else (Devin, Factory, Copilot, Cursor, Codex, Jules, Claude Code) gives you **an agent plus triggers**: an issue, @mention, Slack/Linear message, cron or webhook starts it, and the output is a PR. Multi-stage, configurable pipelines are rare. Warp's blueprints and Factory's Missions come closest.
- **No product we checked scans a repo and *proposes a workflow*.** Repo onboarding today means preparing an environment (Devin blueprints, Cursor snapshots, Copilot setup steps), adding context (AGENTS.md, DeepWiki, AutoWiki), or scoring readiness (Factory Agent Readiness). Warp's wizard adds default automations per connected tool, not per repo.
- **Stats are either org-level usage/ROI or run-level grading.** Neither gives a per-step funnel for a team's own workflow (time in stage, gate rejection and loop-back rate, cost and success per step, AI vs human per step). That is the clearest gap.

## Per-product findings

### Warp: Factories (and Oz cloud agents)

- **Configurable workflow:**
  - A factory is a versioned tree of YAML and Markdown rooted at `factory.yaml`, with `repositories`, `agentDefaults`, and an optional `blueprint`. ([factory-as-code](https://docs.warp.dev/factories/factory-as-code/))
  - A blueprint has a `stages` map. Each stage names a worker, a `prompt`, and a `to` transition. A transition can be an ordered list with prose `when` conditions, for example "rejected plan loops back to planning". Stages can be nested in groups.
  - Triggers are automations (`provider` + `event` + `filter`, or a UTC `cron`), such as a GitHub `issue_labeled` event with the label `factory-ready`. ([factory-as-code](https://docs.warp.dev/factories/factory-as-code/), [automations](https://docs.warp.dev/factories/automations/))
- **Agents:**
  - One "Foreman" routes work to specialised agents (`agentType` such as `FOREMAN`, `REVIEW`, `IMPLEMENT`). Each agent can override the model and harness.
  - Any MCP-capable coding agent and any frontier or open-weight model can be used. ([warp.dev](https://www.warp.dev/), [factory-as-code](https://docs.warp.dev/factories/factory-as-code/))
- **AI vs human:**
  - Stages can declare `gates` (a question for a person, with a `prompt` and allowed `outputs`, plus an optional `when` condition). Typical stages are triage → spec → implement → verify → ship → monitor, with human review at spec, code, and QA.
  - The factory "stops only where you decide", and merging stays a human decision. Humans approve; they are not modelled as stage *executors*. ([Factories](https://www.warp.dev/factories), [factory-as-code](https://docs.warp.dev/factories/factory-as-code/))
- **Repo onboarding:**
  - Connecting GitHub, GitLab.com, or Azure DevOps gives repo access plus work-source events. The setup wizard adds *default automations per connected tool* as "starting points". Example automations live in a `warp-factory-examples` repo.
  - The docs describe no automatic repo scan that suggests a workflow. ([connect-your-factory](https://docs.warp.dev/factories/connect-your-factory))
  - Each run checks out the relevant code on its execution host. ([warp.dev](https://www.warp.dev/))
- **Stats:**
  - **Scorers** grade a sample of completed runs (25% by default) against a rubric. Built-in scorers cover code quality, efficiency, and procedure compliance. Each run gets a classification, a score, and reasoning. ([scorers](https://docs.warp.dev/factories/measure-and-improve/scorers/), [blog, 2026-08-26](https://www.warp.dev/blog/engineering-self-improving-software-factories))
  - **Benchmarks** replay historical tasks to compare models, harnesses, and configs on "correctness, quality, efficiency, verbosity, cost", with Pareto graphs of cost against quality. ([benchmarks](https://www.warp.dev/factories/benchmarks))
  - A **self-improvement** agent batches scorer failures every few hours and opens PRs against the factory config and skills. ([blog](https://www.warp.dev/blog/engineering-self-improving-software-factories))
  - The Oz web app lists runs with status, source, artifacts, and cost per run. The docs describe no aggregate metrics dashboard. ([Oz web app](https://docs.warp.dev/agent-platform/cloud-agents/oz-web-app/))
  - Neither benchmarks nor scorers mention merge rate, time in stage, or per-stage throughput.
- **Go-to-market:**
  - Usage-based pricing per agent run. Sales-led pilots are offered to teams of 10+ engineers. Runs are hosted by Warp or self-hosted in your VPC.
  - Work comes in from Slack, Linear, Jira, GitHub, GitLab, and Teams. ([warp.dev](https://www.warp.dev/), [Factories](https://www.warp.dev/factories))

### Devin (Cognition)

- **Workflow:**
  - Sessions are started by Automations (Slack, Teams, GitHub, Linear, schedule, webhook). **Playbooks** are reusable shared prompts, and **Skills** are SKILL.md procedures.
  - Linear tickets can be assigned to Devin and turned into PRs via labels or @mentions. There is no multi-stage pipeline model. ([Automations](https://docs.devin.ai/product-guides/automations.md), [Playbooks](https://docs.devin.ai/product-guides/creating-playbooks.md), [Linear](https://docs.devin.ai/integrations/linear.md))
- **AI vs human:**
  - Humans guide live sessions through session tools and act on **Devin Review** findings on PRs (auto-review, review instructions).
  - No configurable approval-gate workflow appears in the docs. ([Session tools](https://docs.devin.ai/work-with-devin/devin-session-tools.md), [Devin Review](https://docs.devin.ai/work-with-devin/devin-review.md))
- **Repo onboarding (the strongest here):**
  - Devin can *generate an environment blueprint from your repo*, which you review before snapshots are built. ([Blueprints](https://docs.devin.ai/onboard-devin/environment/blueprints.md), [repo setup](https://docs.devin.ai/tutorial-library/repo-setup.md))
  - DeepWiki indexes the repo into docs and diagrams, and Ask Devin answers questions about it.
  - Knowledge is "onboarding a new employee with the relevant organizational context". Memory persists across sessions. ([Index a repo](https://docs.devin.ai/onboard-devin/index-repo.md), [DeepWiki](https://docs.devin.ai/work-with-devin/deepwiki.md), [Knowledge](https://docs.devin.ai/onboard-devin/knowledge-onboarding.md))
- **Stats:**
  - **Session Insights** shows, per session: ACU usage, message count, size, task category, detected problems with a timeline, suggested prompt rewrites, and which knowledge items helped. ([Session Insights](https://docs.devin.ai/product-guides/session-insights.md))
  - Admins also get ACU budgets, personal analytics, Devin Coach (prompt-efficiency analytics), and an Analytics API. ([llms.txt index](https://docs.devin.ai/llms.txt))

### Factory (factory.ai, now factory.com)

- **Workflow:**
  - **Missions** cover large multi-feature work. You plan the work with Droid, approve the plan, and then an orchestrator runs workers through milestones under "Mission Control". You can pause or redirect it; the docs say "Missions are not fire-and-forget". ([Missions](https://docs.factory.com/missions/overview.md))
  - There are three interaction modes (Normal, Spec, Mission), plus custom subagents with their own prompt, model, and tool policy, and lifecycle hooks.
  - Work can be delegated from Linear and Slack, and Droid can do automated GitHub code review. Droid Exec, an Execute API, and Python/TypeScript SDKs cover headless use. ([docs index](https://docs.factory.com/llms.txt))
- **AI vs human:** autonomy levels (Off/Low/Medium/High), permission rules, Droid Shield, and a sandbox. ([autonomy levels](https://docs.factory.com/autonomy-and-safety/auto-run.md))
- **Repo onboarding:**
  - **Agent Readiness** scores a repo across 9 pillars (style and validation, build, testing, docs, dev environment, observability, security, task discovery, product and experimentation) into 5 levels, from Functional to Autonomous. It is available as `/readiness-report`, a dashboard, and an API, and `/readiness-fix` remediates failing criteria. ([Agent Readiness](https://docs.factory.com/agent-readiness/overview.md))
  - AutoWiki generates repo wikis.
  - This is the closest thing to "Isengard scans the repo", but it scores the repo. It does not propose a workflow.
- **Stats:**
  - **Factory Analytics** is org-level. It covers consumption (credits, autonomy ratio, tool calls, file operations), users, activity by client, and productivity (files changed, commits, PRs, changes by language). Its stated aim is to "connect agent usage to the work you actually merged". ([Analytics](https://factory.com/product/analytics))
  - There are also an Analytics API, OpenTelemetry export, and an Effectiveness dashboard. ([docs index](https://docs.factory.com/llms.txt))

### GitHub Copilot coding agent (now "Copilot cloud agent")

- **Workflow:**
  - You assign an issue to "Copilot", or start it from the agents panel, VS Code, an `@copilot` mention on a PR, or automations. It runs in an ephemeral environment built on GitHub Actions and produces one PR per task.
  - Jira, Linear, and Azure Boards integrations create PRs directly. ([About cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent))
- **Configuration:** custom instructions, **custom agents** ("specialized versions of Copilot for different tasks"), Memory (preview), hooks, MCP, and skills. ([About cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent))
- **GitHub Agentic Workflows (gh-aw)** is a GitHub Next project: Markdown-plus-frontmatter workflows that compile to Actions. They use "safe outputs" (the agent emits intent and a scoped app performs it). PRs are always drafts and the agent never merges. ([GitHub blog, 2026-07-08](https://github.blog/ai-and-ml/github-copilot/automating-cross-repo-documentation-with-github-agentic-workflows/))
- **Limits:**
  - Only GitHub-hosted repos, one repo per task, and one branch at a time.
  - Each session has a hard limit of 59 minutes.
  - Usage costs Actions minutes plus AI credits.
  - ([About cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent))
- **Stats:**
  - The Copilot usage metrics API and dashboard show org-level adoption and impact: PRs merged per user per month, time to merge, and total PRs merged.
  - Repository-level reports include PRs created by the cloud agent and PRs reviewed by Copilot.
  - ([usage metrics](https://docs.github.com/en/copilot/reference/copilot-usage-metrics/copilot-usage-metrics))

### Cursor: Cloud Agents and Automations

- **Cloud agents:**
  - They run in isolated VMs and can be started from the web, mobile, desktop, Slack, Linear, a GitHub/Bitbucket `@cursor` comment, or the API.
  - The environment comes from agent-led setup, a snapshot, or a Dockerfile in `.cursor/environment.json`.
  - They produce "merge-ready PRs with artifacts" (screenshots, video, logs). Teammates view a shared agent read-only. ([Cloud agents](https://cursor.com/docs/cloud-agent))
- **Automations:**
  - Triggers are cron, PR/push/CI events (GitHub, GitLab, Bitbucket), Slack, Linear, Sentry, PagerDuty, or webhooks.
  - Each automation is one prompt plus tools plus repo context, run as yourself or as a service account.
  - Reviews can be enabled (approve or request changes). A managed "PR Routing & Approval" agent can route PRs and approve low-risk changes.
  - Each automation is a single step, not a multi-stage pipeline. ([Automations](https://cursor.com/docs/automations))
- **Stats:** the cloud-agent docs cover environment and build details, not outcome metrics. ([Cloud agents](https://cursor.com/docs/cloud-agent))

### OpenAI Codex

- **Surfaces:**
  - Codex Cloud runs tasks with reusable cloud environments.
  - GitHub integration covers Code Review, Security Review, `@codex review`, and automatic reviews. Rules live in AGENTS.md.
  - Slack and Linear integrations, plus a Codex GitHub Action, `codex exec`, an SDK, and an App Server for embedding.
  - ([docs index](https://learn.chatgpt.com/docs/llms.txt))
- **Approvals:** sandbox modes, approvals, an "auto-review" of approval requests, and rules. ([docs index](https://learn.chatgpt.com/docs/llms.txt))
- **Stats:** enterprise workspace analytics, an Analytics API, and usage insights, focused on usage and credits. ([docs index](https://learn.chatgpt.com/docs/llms.txt))

### Others

- **Google Jules:**
  - An async agent in a VM. You pick a repo and branch, and Jules shows **a plan you approve before it changes code**.
  - It uses setup scripts and AGENTS.md. Scheduled tasks and a REST API are documented on separate pages. ([Jules docs](https://jules.google/docs))
- **Claude Code GitHub Actions:**
  - `@claude` on issues or PRs, or a `prompt` on any GitHub event (including cron), with skills and plugins and CLAUDE.md for standards.
  - Only users with write access can trigger it, and bots are blocked by default.
  - Usage analytics are on a separate dashboard. ([GitHub Actions docs](https://code.claude.com/docs/en/github-actions))
- **Sweep:**
  - Has pivoted away from GitHub issue-to-PR. It is now a JetBrains IDE plugin (autocomplete, agent chat), with its latest changelog entry in Jan 2026.
  - It is no longer a factory competitor. ([changelog](https://docs.sweep.dev/changelog))

## Comparison

| | Configurable multi-step workflow | Human steps | Repo onboarding | Performance stats |
|---|---|---|---|---|
| **Warp Factories** | Yes: YAML blueprint with stages, conditional loops, triggers | Approval gates per stage; merge is human | Connect forge; default automations per tool; no repo-specific suggestion | Run scorers, benchmark replays (cost/quality), self-improvement PRs, cost per run |
| **Devin** | Triggers + playbooks/skills; single session | Live steering, PR review | Auto-generated env blueprint, DeepWiki, knowledge | Per-session insights, ACU analytics |
| **Factory** | Missions (plan → orchestrated milestones) | Plan approval, autonomy levels | Agent Readiness score + fixes, AutoWiki | Org analytics: credits, autonomy ratio, PRs/commits |
| **Copilot cloud agent** | Issue → PR; custom agents; gh-aw (experimental) | PR review; drafts only in gh-aw | Setup steps in Actions; instructions | Org PRs merged, time to merge |
| **Cursor** | Single-step automations | Review/approve tools; read-only sharing | Agent-led env setup, snapshot | Not documented |
| **Codex** | Cloud tasks, GH Action | Sandbox approvals, auto-review | Cloud environments, AGENTS.md | Workspace usage analytics |
| **Jules** | Single task | Plan approval | Setup scripts, AGENTS.md | Not found |

## Gaps Isengard can own

Warp covers "factory-as-code with gates and self-improvement", so Isengard has to win on the points below rather than on the concept.

1. **Repo scan → *suggested* workflow.** No product we checked infers a workflow from the repo itself: its stack, CI, test coverage, branch protection, CODEOWNERS, issue labels, and PR history. Devin generates environments, Factory scores readiness, and Warp adds generic per-tool defaults. Isengard can propose "your team's pipeline" on day one, with each step's AI/human assignment explained.
2. **Humans as step executors, not just approvers.** Competitors model people as gates or reviewers. Isengard can let any step be owned by a human, an AI, or AI-with-approval, and flip that per step as trust grows. That makes it a workflow tool for mixed teams, not only an agent orchestrator.
3. **Per-step funnel stats aimed at tuning.** Warp grades runs and benchmarks configs, while Factory, Copilot, and Devin report org-level usage and ROI. None of the docs show stage-level operational metrics for a team's own pipeline:
   - time in stage
   - gate rejection and loop-back rate
   - rework per step
   - cost and success rate per step, AI vs human
   - where issues stall

   Pair those metrics with recommendations like "move step X to AI, it passes review 95% of the time".
4. **Visual, low-friction configuration.** Warp's blueprint is YAML plus Markdown that you author yourself. Cursor and Devin automations are one trigger and one prompt. A visual pipeline editor backed by versioned config would suit teams that won't hand-write `factory.yaml`.
5. **Self-serve for small teams.** Warp Factories is sales-led, aimed at 10+ engineers, and priced per run. "Paste a GitHub link, get a working pipeline in minutes" is an open self-serve wedge.
6. **Not tied to one agent or forge.** Copilot is GitHub-only, has a 59-minute session cap, and runs one repo per task. Devin, Cursor, and Codex each push their own agent. Warp already allows any harness, so neutrality is table stakes against Warp, but it is a real advantage against the rest. Isengard could also *orchestrate* those agents (Copilot, Codex, Claude Code, Devin) as step executors.

## Open questions / not verified

- Warp's marketing mentions "observer agents" and the factory learning "how you use your tools". The docs we read describe only scheduled self-improvement runs over scorer failures. Check whether Warp has added repo or tool analysis since.
- The Copilot metrics page was truncated at the exact `pull_requests` field names. Check before claiming exact parity.
- Nobody's docs show an aggregate per-stage dashboard. This is "absent from the docs", not "proven absent from the products". A hands-on trial of Warp Factories would confirm it.

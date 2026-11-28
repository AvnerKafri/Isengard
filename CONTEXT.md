# Isengard

Isengard is a software factory: a team connects a GitHub repo, and work flows through a configurable flow of steps, each run by an AI agent or a human, until it lands as merged code.

## Language

**Factory**:
Isengard set up on one connected GitHub repo. A factory has exactly one **Workflow**.
_Avoid_: project, pipeline

**Workflow**:
A graph of **Steps** joined by arrows, with one **Entry point** per **Work item** kind (for example, bugs enter at code, specs enter at product). Every piece of work in a **Factory** flows through it.
_Avoid_: pipeline, process

**Entry point**:
The **Step** where new **Work items** of a given kind enter the **Workflow**. Children of a split enter at the entry point for their own kind.

**Step**:
One stage in a **Workflow**. Each step has a **Step type** and an **Owner**, plus its own instructions and, optionally, an **Approval gate**.

**Step type**:
What a **Step** does, from a fixed catalog. One of:
- **Product**: turns a **Work item**'s description into a **Spec**.
- **Breakdown**: turns a **Spec** into child **Work items**. The only step type that splits.
- **Code**: turns a task (plus its parent's **Spec**) into a branch and an open pull request.
- **Test**: waits for the pull request's CI checks. Green moves on; red is a **Rejection**.
- **Review**: reads the pull request against the **Spec** and approves it or asks for changes (a **Rejection**).
- **Merge**: merges the approved pull request, which makes the **Work item** done.
A team cannot add its own step types; a generic custom type is a possible later extension.
_Avoid_: stage, node

**Owner**:
Who runs a **Step**: an **AI** agent, a **human**, or **automatic** (Isengard itself, with no thinking and no AI spend). Product, Breakdown, Code and Review are AI or human; Test and Merge are always automatic. A person who wants to press merge themselves puts an **Approval gate** on Merge.
_Avoid_: assignee, runner

**Spec**:
The written description of what to build, produced by a Product **Step** and kept in Isengard (not on GitHub). Not to be confused with the spec **kind** of **Work item**, which is a work item that still needs one.
_Avoid_: PRD, requirements doc

**Run**:
One attempt of one **Step** on one **Work item**. A work item that goes through the code step three times has three code runs.
_Avoid_: execution, attempt

**Rejection**:
A **Run** that fails, or whose output a human turns down. The **Work item** goes back to the nearest earlier **Step** run by an AI or a human (automatic steps are skipped), carrying the reason, and a new **Run** of that step starts. For example, a Review asking for changes goes back to Code, not to Test.
_Avoid_: failure (too vague), bounce

**Approval gate**:
A setting on a **Step**: when its **Run** finishes, the **Work item** waits until a person approves (it moves to the next step) or rejects it (a **Rejection**). Approving is not a step of its own.
_Avoid_: approve step. Not the same as a Review **Step**, which does real work reading the code.

**Work item**:
The unit of work that moves through a **Workflow**. It has a **kind** (for example spec, bug, task) and may link to a GitHub issue, but doesn't have to. A work item can **split** into several child work items as it passes through the workflow (for example, a spec splits into many development tasks). A parent that has split waits at the split and is done only when all its children are done or dropped.
_Avoid_: issue (reserved for a GitHub issue), ticket, card

**Work item state**:
Where a **Work item** stands right now. One of:
- **Queued**: waiting for a **Step** to pick it up (for a human step, in that person's queue).
- **Running**: a **Run** is in progress.
- **Awaiting approval**: the run finished and the step has an **Approval gate**.
- **Split**: a parent waiting on its children.
- **Blocked**: stopped for a reason that is not about the quality of the work, and a person has to act. The reason is recorded: **over budget** (the work item hit its **Budget**), **key failed** (the team's **API key** is out of credit, revoked or rate limited), or **CI silent** (a Test step's checks did not report within an hour). Once a person fixes the cause, it goes back to **Queued**; or they drop it.
- **Done**: it reached the end of the **Workflow**, or, for a parent, all its children are done or dropped.
- **Dropped**: a person cancelled it; it is kept for the stats.
A **Rejection** is not a state: the work item goes back to **Queued** at the earlier step.
_Avoid_: status, rejected, stuck

**API key**:
The team's own Anthropic API key, which pays for every AI **Run** in its **Factory**. The team gives it before the first repo scan; Isengard never pays for AI.
_Avoid_: token (reserved for GitHub tokens), credits

**Budget**:
The most AI money one **Work item** may spend across all its **Runs**. Each **Factory** sets a default; a person can raise it for a single work item. Reaching it makes the work item **Blocked** (over budget).
_Avoid_: limit, quota, cap

**Estimated cost**:
What Isengard calculates an AI **Run** cost: the tokens the run used times the model's list price. Totals per **Step**, **Work item** and **Factory** are sums of runs. It is an estimate, because the team's real Anthropic bill can differ.
_Avoid_: cost (unqualified), spend, price

**Repo scan**:
What Isengard does when a repo is connected: it reads facts about the repo (CI on pull requests, rules on the default branch, issue labels, recently active people, stack and conventions) and builds a **Draft workflow** from them. Fixed rules choose the **Steps**, **Owners**, **Approval gates**, **Work item** kinds and **Entry points**; one AI **Run** on the team's **API key** writes each step's instructions. A scan never stops at an error: if the AI part fails, the draft still appears with generic instructions.
_Avoid_: analysis, onboarding, import

**Draft workflow**:
A **Workflow** suggested by a **Repo scan** that nothing runs through yet. Each **Step** carries a **Why note** saying which repo fact led to it. The team edits it and confirms it with **Start factory**, after which it is the **Factory**'s workflow.
_Avoid_: template, proposal

**Why note**:
The short reason shown on a **Step** of a **Draft workflow** or on a **Scan again** suggestion, naming the repo fact behind it (for example, "Test: your repo runs CI on pull requests").
_Avoid_: explanation, hint

**Scan again**:
A **Repo scan** a person starts on a running **Factory**. It does not replace the **Workflow**: it lists suggested changes, each with a **Why note**, which the team accepts or dismisses one by one. It never undoes the team's own edits and never starts by itself.
_Avoid_: rescan, resync, refresh

**Issue**:
A GitHub issue, and only that. A **Work item** may link to one.

## Relationships

- A **Factory** belongs to exactly one GitHub repo, and a repo has at most one **Factory**.
- A **Factory** has exactly one **Workflow**. Several workflows per factory is a possible later extension.
- A **Work item** may split into many child **Work items**; each child has one parent.
- A **Step** has many **Runs**; each **Run** belongs to one **Step** and one **Work item**.
- A rejected **Work item** always goes back to the nearest earlier **Step** whose **Owner** is AI or human (configurable targets are a possible later extension).
- Each **Step** has exactly one **Step type** and one **Owner**; several steps in a **Workflow** may share a type.
- A **Work item** has at most one **Spec**; its children can read their parent's.
- **Specs** and child **Work items** live only in Isengard. GitHub sees branches, pull requests and pull request reviews. A linked **Issue** gets one comment linking to its work item and is closed by the pull request when it merges.
- A **Workflow** has one **Entry point** per **Work item** kind; several kinds may share one.
- In a **Workflow**, each **Step** has one way forward; paths from different **Entry points** may merge into a shared path. Branching by outcome and parallel paths are possible later extensions.
- A **Factory** has one **API key** and a default **Budget**; each **Work item** has its own **Budget**, starting at that default.
- A **Factory** starts from one **Draft workflow**, made by its first **Repo scan**; later scans only suggest changes.
- Any **Step** may have an **Approval gate**; time waiting at a gate is counted apart from time spent in the **Run**.

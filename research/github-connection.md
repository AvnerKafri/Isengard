# GitHub connection: app type, permissions, events, onboarding

Research for issue #7. Question: how should Isengard connect to GitHub so that a user can paste a repo link and get going with no setup?

All facts come from docs.github.com (fetched 2026-11-28). Each section lists its sources. Lines marked **(inference)** are my reasoning, not a doc statement. Lines marked **(verify)** are standard GitHub behaviour that I could not re-read on the page during this pass (the page was truncated or the fetch failed). Check them before relying on them.

## TL;DR

- **Build a GitHub App, not an OAuth app.** Use installation tokens for the factory's own work (branches, PRs, merges, issue sync). Use the app's *user* access token only to sign the user in and prove which installations they can reach.
- Ask for fine-grained repo permissions: Metadata R, Contents RW, Pull requests RW, Issues RW, Checks R, Commit statuses R, Actions R. Add **Workflows RW** only if agents may edit `.github/workflows/*`, and **Administration R** only if we must read classic branch protection. Ask for no organization permissions, so repo admins can install the app without an org owner.
- Subscribe to these webhooks: `issues`, `issue_comment`, `pull_request`, `pull_request_review`, `push`, `check_suite`, `check_run`, `status`, `workflow_run`, `create`/`delete`, `repository`, and `label` (optional). `installation*` and `github_app_authorization` arrive automatically.
- **"Zero setup" really means "one click".** A repo is reachable only after someone installs the app on that account or org. Paste-a-link has to detect whether the app is installed and, if it isn't, send the user to the install page with the repo preselected. If the user lacks the rights to install, GitHub sends an install *request* to the org owner, and onboarding stalls until the owner acts.
- Rate limits: 5,000 req/h per installation, scaling to 12,500 (15,000 on Enterprise Cloud). Secondary limits: 100 concurrent requests, 900 REST points/min, **80 content-creating requests/min and 500/h**. That last limit is the one an agent factory will actually hit.

## 1. GitHub App vs OAuth app

GitHub: "In general, GitHub Apps are preferred over OAuth apps."

| | GitHub App | OAuth app |
|---|---|---|
| Permissions | Fine-grained, per resource, read or write. Issues and PRs can be granted without contents. | Coarse scopes. Issues, PRs and contents all need `repo`. |
| Repo access | Only the repos chosen at install time | Every repo the user can reach |
| Tokens | Installation token lasts 1 h. User token lasts 8 h, refresh token 6 months. | Long-lived by default |
| Acts without a user | Yes. Keeps working if the installer leaves the org. | No. Loses access when the user does. |
| Webhooks | One app webhook covers every installed repo. Removed automatically on uninstall. | Per-repo or per-org hooks that must be created and cleaned up by hand |
| Rate limit | Scales with installations, repos and users | Shares the user's 5,000/h |
| Org policy | Not subject to OAuth app access restrictions. Owner or repo admin installs. | If restrictions are on, an owner must approve |

Why this fits Isengard **(inference)**: agents work around the clock and must not depend on one person's account. We need a per-repo blast radius, and one webhook endpoint for every customer. Installation tokens attribute activity to the app ("Installation access tokens will attribute activity to your app"). That gives a clear "Isengard bot" identity on branches, PRs and comments. When a human starts an action from the Isengard UI, use a user access token so the action is credited to that person ("should always use a user access token instead of an installation access token" for actions taken for a user).

The only case where an OAuth app wins is enterprise-level objects, because GitHub Apps can't get enterprise permissions. Isengard doesn't need those.

Sources: [Differences between GitHub Apps and OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps), [Best practices for creating a GitHub App](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/best-practices-for-creating-a-github-app), [Generating a user access token](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-user-access-token-for-a-github-app), [Generating an installation access token](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)

## 2. Minimum permissions

GitHub Apps start with no permissions. "You should select the minimum permissions required for the app." The app's owner can add permissions later, but **every installing account owner must approve the change**. Until they do, an installation "will continue to use the old permissions". So choose the v1 set carefully up front.

| Capability | Endpoint(s) | Permission |
|---|---|---|
| Repo info, rulesets for a branch | `GET /repos/{o}/{r}`, `GET /repos/{o}/{r}/rules/branches/{branch}`, `GET .../rulesets` | **Metadata: read** (always granted) |
| Scan code: language, tests, CI config | `GET .../contents/{path}`, `GET .../git/trees/{sha}` | **Contents: read** |
| Create branches, push commits | `POST .../git/refs`, `PATCH .../git/refs/{ref}`, `POST .../git/blobs/trees/commits` | **Contents: write** |
| Merge PR | `PUT .../pulls/{n}/merge` | **Contents: write** (verify: the PR permission may also be accepted) |
| Open/update PRs, request reviewers, update branch | `POST .../pulls`, `PUT .../pulls/{n}/update-branch`, `POST .../requested_reviewers` | **Pull requests: write** |
| Read/write issues, comments, labels | `POST/PATCH .../issues`, `.../issues/{n}/comments`, `GET .../labels` | **Issues: write** |
| CI results (Checks API) | `GET .../commits/{ref}/check-runs`, `.../check-suites` | **Checks: read** |
| CI results (legacy statuses) | `GET .../commits/{ref}/status` | **Commit statuses: read** |
| Actions runs and logs (failure diagnosis) | `GET .../actions/runs`, `GET .../actions/jobs/{id}/logs` | **Actions: read** |
| Classic branch protection | `GET .../branches/{b}/protection` | **Administration: read** (see the trade-off below) |
| Edit `.github/workflows/*` | contents writes to workflow files | **Workflows: write** (verify: GitHub rejects pushes that touch workflow files without it) |

Choices that affect onboarding:

- **Leave out Administration if we can.** Repo admins can install an app in an org only "if the app does not request any organization permissions or the 'Repository administration' permission." Asking for Administration (even read) means only an org owner can install the app. That is the biggest single cause of friction. Rulesets can be read with Metadata alone. Only *classic* branch protection needs Administration. **(inference)** Ship v1 without Administration, read rulesets, and treat a protection-related merge failure (405/422 on merge) as the signal. Offer Administration later as an opt-in upgrade.
- **Leave out Workflows by default (inference).** Write access to CI config is the scariest grant for security reviewers. Make it a separate opt-in.
- Ask for no organization permissions. Ask for no Checks *write* unless Isengard will post its own check runs. That would be a nice later feature: an "Isengard gate" status on PRs.
- A user access token has only "permissions that both the user and the app have". The same intersection applies to repo access.

Sources: [Choosing permissions for a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app), [Permissions required for GitHub Apps](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps), [Installing a GitHub App from a third party](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party)

## 3. Webhook events

One app-level webhook URL with a webhook secret. Validate every payload's signature (best-practices page). "Only subscribe to the webhook events that your app needs", and prefer webhooks over polling.

| Event | Needs | Why Isengard wants it |
|---|---|---|
| `installation` | automatic (cannot subscribe manually) | Install, uninstall, suspend: create or tear down the workspace |
| `installation_repositories` | automatic | Repos added to or removed from the installation |
| `installation_target` | automatic | Account renamed |
| `github_app_authorization` | automatic | A user revoked their token. Stop using it or get 401s. |
| `issues` | Issues R | Issue sync: opened, edited, labeled, closed, assigned |
| `issue_comment` | Issues R | Comments on issues **and PRs**: human feedback to agents, slash commands |
| `pull_request` | Pull requests R (verify) | PR opened, synchronized, merged, closed: advance the workflow step |
| `pull_request_review` (+ `_comment`) | Pull requests R (verify) | Review approvals or change requests: the human review step |
| `push` | Contents R (verify) | New commits on factory branches or the default branch |
| `create` / `delete` | Contents R | Branch or tag created or deleted. Not sent when more than 3 tags change at once. |
| `check_suite` / `check_run` | Checks R | CI finished: the test step passes or fails |
| `status` | Commit statuses R (verify) | CI systems that use the legacy Status API |
| `workflow_run` (+ `workflow_job`) | Actions R (verify) | Richer GitHub Actions results and logs |
| `repository` | Metadata R (verify) | Repo renamed, archived, transferred, default branch changed |
| `label` | Metadata R | Optional: label catalog changes, if workflow states map to labels |
| `repository_ruleset` | Administration R (verify) | Only if we take Administration |
| `merge_group` | Merge queues R | Only if we support repos that use merge queues |

Notes: payloads over 25 MB are dropped. Do not assume `sender` is the human who caused an event, because it can be `ghost`.

Source: [Webhook events and payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads)

## 4. Paste-a-link onboarding flow

Facts:
- Install URL: `https://github.com/apps/APP-NAME/installations/new`, which accepts a `state` query parameter that GitHub returns afterwards. The setup URL receives `installation_id` after install. "Bad actors can hit this URL with a spoofed `installation_id`." Verify it with a user access token instead (`GET /user/installations`).
- To check whether the app is installed on a repo: `GET /repos/{owner}/{repo}/installation` (authenticated as the app with a JWT). Alternatives: `/orgs/{org}/installation`, `/users/{username}/installation`.
- Who can install: anyone on their personal account. Org owners on the org. Repo admins in an org only for repos they administer, and only if the app asks for no org permissions or Administration, and the owners haven't blocked admin installs. If the owner already installed the app, admins can add their own repos.
- If a member can't install, they can still pick the org. The button becomes "Request" or "Install and request", and GitHub emails the org owner, who can change the repo selection and decide. (Requests work only from the app's own install page, not from Marketplace.)
- Users choose "All repositories" or "Only select repositories". Apps always have read-only access to public repos.
- Public vs private app: private apps install only on the owning account, so **Isengard's app must be public** (it doesn't have to be listed on Marketplace).

Recommended flow **(inference)**:
1. The user signs in with GitHub (the app's user-to-server OAuth flow, which needs no install). Isengard gets a user token.
2. The user pastes `github.com/owner/repo`. Isengard calls `GET /repos/{owner}/{repo}/installation` with the app JWT.
   - **Installed and the repo is included:** continue. Confirm with `GET /user/installations/{id}/repositories` that this user can actually see the repo, so a stranger can't attach someone else's repo.
   - **Installed but the repo isn't selected:** send the user to the installation's settings to add the repo, or to the install URL again. `installation_repositories` tells us when it's done.
   - **Not installed:** redirect to `.../installations/new?state=<signed nonce + repo>`. Wait for the `installation` webhook or the setup-URL redirect, verify, continue.
   - **The user can't install (org member, not admin or owner):** show "Request sent to your org owner". Park the onboarding with a pending state, and resume it on the `installation` webhook. Optionally let them share a link with the owner.
3. **Scan before install, for public repos only (inference):** the unauthenticated or user-token API can read public repos, so a preview scan can be shown *before* install. That makes the install click feel worth it. Private repos can't be scanned until the app is installed.
4. Once installed, run the scan with the installation token. Propose the workflow.

Sources: [Sharing your GitHub App](https://docs.github.com/en/apps/sharing-github-apps/sharing-your-github-app), [About the setup URL](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/about-the-setup-url), [Installing from a third party](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party), [Requesting a GitHub App from your organization owner](https://docs.github.com/en/apps/using-github-apps/requesting-a-github-app-from-your-organization-owner), [Generating an installation access token](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app), [About creating GitHub Apps](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/about-creating-github-apps)

## 5. Rate limits

- Installation token: at least 5,000 req/h. Plus 50/h for each repo over 20 and each org user over 20, capped at 12,500/h. Enterprise Cloud orgs get 15,000/h.
- User access token: shares the user's 5,000/h with their PATs and other apps.
- Secondary limits: at most 100 concurrent requests, shared with GraphQL. 900 points/min for REST (GET = 1, writes = 5). **About 80 content-creating requests/min and 500/h**, and some endpoints are lower. These cover comments, issues, PRs and commits.
- Handling: obey `x-ratelimit-reset` / `Retry-After`. Otherwise use exponential backoff with a retry cap.
- Installation tokens last 1 h and can be narrowed to specific repos (up to 500) and to a subset of permissions. **(inference)** Mint a narrowed token for each job and agent run.

**(inference)** The 500 content-creations per hour limit per installation is the real ceiling for a busy factory, where many agents comment, commit and open PRs in one org. Batch commits through the Git Data API (one commit per tree, not one per file), keep comments few, and queue writes per installation.

Sources: [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [Best practices](https://docs.github.com/en/apps/creating-github-apps/about-creating-github-apps/best-practices-for-creating-a-github-app)

## 6. Risks and blockers for zero-setup

1. **An install is unavoidable.** No GitHub App or OAuth flow reaches a private repo without a one-time grant. "Zero setup" should be defined as one click by someone allowed to install.
2. **The org-owner gate.** In orgs where the user is neither owner nor repo admin, or where owners blocked admin installs, onboarding needs the owner. We can only make the request path smooth.
3. **Permission creep is costly.** Each new permission needs re-approval from every installing account, and old installs keep the old set. Get v1 right. Keep risky grants (Administration, Workflows) as separate opt-in upgrades.
4. **Branch rules can block agent merges.** Required reviews, required checks and rulesets apply to the app too. **(verify)** An app can't count as the approving reviewer for its own PR. Also, enabling "bypass" requires the customer to add the app to the ruleset bypass list. Design the merge step so it waits for human approval when rules require it.
5. **CI trigger loops (inference / verify):** pushes and PRs made with an installation token *do* trigger the customer's GitHub Actions workflows (only `GITHUB_TOKEN` events are suppressed). That is what we want for the test step, but it costs the customer Actions minutes.
6. **Private key custody.** The app's private key unlocks every customer installation. Keep it in a KMS or vault and never hard-code it.
7. **Spoofed setup redirects.** Never trust `installation_id` from the redirect. Verify it with the user token.
8. **Enterprise / GHES:** GitHub Enterprise Server needs its own app registration per instance. That is out of scope for v1 **(inference)**.

## Open questions

- Do we need classic branch protection detail at scan time, or are rulesets plus merge-failure handling enough? This decides whether we take Administration R.
- Should agents ever edit CI workflow files (Workflows RW)?
- Should Isengard post its own check run on PRs (Checks RW)?

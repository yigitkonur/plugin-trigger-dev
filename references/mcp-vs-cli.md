# MCP vs CLI vs REST: which to use, and what to do when one is missing

The Trigger.dev MCP server (`npx trigger.dev@latest mcp`, shipped by this plugin) is for **live account and run data**. The `trigger.dev` CLI is for **project lifecycle with flags**. REST is for callers with no Node. Tool list: https://trigger.dev/docs/mcp-tools · CLI: https://trigger.dev/docs/cli-introduction.

## Rules that never bend

1. **Always pass the environment.** MCP project tools default to `dev` (from 4.9.2 the run tools `get_run_details`, `get_span_details` and `wait_for_run_to_complete` have no default: they find a run's project and environment from its run ID, so an "is prod healthy?" check still needs `get_report` or `list_runs` with an explicit environment); CLI `deploy`, `promote`, `env *`, `runs *` and `report` default to `prod`; MCP `deploy` and `list_deploys` default to `prod`. "Is prod healthy?" answered from dev data is the classic mistake.
2. **Monorepos:** pass `configPath` (and `projectRef`) to every MCP project tool, from the session fingerprint. Run CLI commands from the directory holding `trigger.config.*`, or pass `--config`.
3. **Which CLI:** version-sensitive commands (`dev`, `deploy`, `build`, `update`) use the project's own devDependency (`pnpm exec trigger …`, `npx trigger …`, or the package.json script). `npx trigger.dev@latest` is for commands that don't build code (login, whoami, env, runs, projects) or repos without a devDependency. CI fails when the CLI and `@trigger.dev/*` versions differ (https://trigger.dev/docs/github-actions).
4. **Codex:** the tools are named `trigger.<tool>` (Claude Code: `mcp__plugin_trigger-dev_trigger__<tool>`). Codex starts the MCP server in the plugin folder, not the project, so pass `configPath` (absolute) and `projectRef` on every project call, not only in monorepos; the session facts print both.
5. **Never trust tool annotations for safety.** Since 4.9.8 the server annotates every tool (read-only, destructive, outside reach) and the earlier wrong ones are fixed (`start_dev_server`, `stop_dev_server` and `switch_profile` were read-only; now they are not), but `initialize_project`, `create_project_in_org`, `create_alert` and `submit_feedback` are annotated non-destructive although they create or send things, so the guard keeps its own tables.

## The remote MCP server (a second server, not the one this plugin ships)

Trigger.dev also runs an MCP server at `https://mcp.trigger.dev/mcp` (OAuth or a personal access token). It shares the tool names above and adds roughly 100 dashboard-side tools (logs, errors, queues, schedules, deployments, alerts, bulk actions, webhooks) that the committed `tools/list` snapshot does not cover. Its changes ask for a confirmation link approved in the dashboard (valid 10 minutes, run again with identical arguments); owners and admins choose which can run without asking. Unattended sessions can send `X-Trigger-Confirmation: text` (or `?confirmation=text`) to get that link as plain text. The prod guard only knows the tools in its tables, so for the remote-only tools the server's own confirmation is the gate. A remote server registered under the name `trigger` has the same `mcp__trigger__` prefix as the guard's tables. Docs: https://trigger.dev/docs/mcp-remote · https://trigger.dev/docs/mcp-remote-tools.

## Decision matrix

| Need | Primary | Fallback (in order) |
|---|---|---|
| Look up an API | local pinned `.mdx` → MCP `search_docs` (no login) → web `.md` (`trigger-ctx docs <topic>`) | `https://trigger.dev/docs/llms.txt` |
| Log in | CLI resumable login: `login --no-browser --no-wait`, the user approves in a browser, then `login --no-browser` (a login idle for 7 days expires from 4.8.4: the CLI and MCP server start a new login instead of an auth error, and in CI the CLI says to log in again; self-host `CLI_LOGIN_IDLE_TIMEOUT_DAYS`, `0` turns it off for new logins) | none; a human step. For CI deploys use trusted publishing (`deploy --auth-method oidc`, `deployment/trusted-publishing`) or an environment key |
| Which account / API URL | CLI `whoami` (answers "You must login first" in seconds when logged out) | MCP `whoami` once logged in; it can hang without a login |
| Create or choose a project | MCP `list_orgs` / `list_projects` (4.9.2+: narrow by `organization` or `search`); CLI `projects create` | dashboard |
| Initialise a repo | CLI `init -y --project-ref … --runtime …` from the package directory | MCP `initialize_project`; manual setup (https://trigger.dev/docs/manual-setup) |
| Start dev | MCP `start_dev_server` (waits up to 30 s) then `dev_server_status` for logs. It takes `configPath` (plus an optional `projectRef` from 4.9.2), which must be the project **directory** holding `trigger.config.*` (a file path fails with `spawn ENOTDIR`): **in a linked git worktree use CLI `dev --branch <name>`**; `dev list` (4.9.3, `--json`) shows the active dev branches and `dev archive --branch <name>` cleans one up | CLI `dev` in the background |
| List registered tasks and payload schemas | MCP `get_current_worker` (explicit environment) | dev server output; dashboard. There is no `get_tasks` tool |
| Trigger a test run | MCP `trigger_task` (`environment: "dev"`); or CLI `tasks trigger <id> --payload '{…}' --wait` (dev unless `--env`; prints the output, exit 1 on failure) | SDK script; REST trigger; dashboard Test |
| Inspect a run | MCP `get_run_details` (via `run-investigator`), `get_span_details` for one span | CLI `runs get` (no trace); dashboard |
| Wait for a run | MCP `wait_for_run_to_complete` | poll `get_run_details` |
| Health, "is prod OK" | MCP `get_report` with `key: "health"` and an explicit environment | CLI `report health --env prod`; REST `/api/v1/reports/health` |
| Metrics, cost, memory, 429s | MCP `get_query_schema` then `query` (TRQL) | REST `/api/v1/query` (secret key only; a CLI PAT got `401 Invalid API key`); dashboard Query page |
| Deploy | **CLI** `deploy --env <e>` (or `--prod`; `--external-id`, `--dry-run`, `--native-build`). With a `TRIGGER_ACCESS_TOKEN` that is an environment key, an omitted `--env` targets that key's environment | MCP `deploy` with explicit `environment` |
| Check a branch builds (CI, no login) | **CLI** `build` (≥ 4.9.8): bundles and indexes like deploy, needs no key, never pushes (`--image` builds the image with Docker; `--skip-index`, `--output <dir>`) | `deploy --dry-run` (needs a login) |
| Roll back | CLI `promote <version> --env <e>` | dashboard |
| Environment variables | CLI `env list/get/set/pull --env <e>` (no dev target). From 4.9.4 secret values never come back through `trigger env`: `get` refuses to print a secret, `pull` skips secrets and, when the environment has any, will not overwrite an existing file even with `--force` (pull into a new one with `--output`). From 4.9.1 `env set --secret-proxy --allowed-domain <d>` stores a value tasks only see as a placeholder (sent only to the allowed domains and, by default, only in `Authorization` and `x-api-key`); `--env` still defaults to prod | dashboard; REST; the `syncEnvVars` extension |
| Preview branches | CLI `deploy --env preview`, `preview archive`; MCP `list_preview_branches` | dashboard |
| Replay or cancel runs | MCP `replay_run` / `cancel_run`; bulk: dashboard | CLI `runs replay/cancel --env <e>` (`-y` in CI). From 4.9.2 `dev`, `env`, `runs`, `tasks trigger`, `webhooks secret` and `report` also accept an environment key in `TRIGGER_ACCESS_TOKEN`, so CI needs no personal login (keep passing `--env`; the guard still asks on an omitted one) |
| Chat-agent smoke test | MCP `list_agents` → `start_agent_chat` → `send_agent_message` → `close_agent_chat` (never prod without asking) | `mockChatAgent` (https://trigger.dev/docs/ai-chat/testing) |
| Webhooks (SDK ≥ 4.8.0) | MCP `list_webhook_endpoints`, `get_webhook_endpoint_details`, `list_webhook_deliveries`, `get_webhook_delivery`, `generate_webhook_secret`, `set_webhook_secret` | CLI `webhooks set-secret` / `generate-secret` (4.8.3+, `--env` defaults to prod, secret never printed unless `--print`); REST webhooks API; dashboard |
| Alerts: what can be watched, list, create, resolve | MCP `list_alert_capabilities` first, then `list_alerts`, `create_alert`, `resolve_alert` (explicit `environment`; prod asks). Alerts on a query result (threshold, absence, match; 4.8.1+, no docs page yet): MCP `create_alert` takes the `custom.query` capability with a `query` and a `signal` from 4.8.9 (read `list_alert_capabilities` first); on older versions use the Query page, Dashboard Agent or the API | dashboard Alerts |
| Custom dashboards | MCP `create_dashboard`, `set_dashboard_widgets`; or `query.dashboards` in a script (SDK ≥ 4.7.5) | dashboard |
| Billing limits, API-key presets and rotation, buying concurrency | **dashboard (a human)** | none |

## Environment-default traps

| Surface | Default | Trap |
|---|---|---|
| CLI `deploy`, `promote` | prod | "deploy this" ships to production |
| CLI `env list/get/set/pull` | prod | `env pull` writes prod variables into `.env.local` and `--show-values` and `get` print them; before 4.9.4 that included secrets, from 4.9.4 secrets are always left out |
| CLI `runs cancel/replay` | prod | cancels a live run |
| CLI `report`, `runs list/get` | prod | read-only; wrong data if you meant dev |
| package.json scripts such as `"deploy:trigger": "trigger deploy"` | prod | the alias hides the default |
| MCP project tools | dev | answers about prod from dev data |
| MCP `deploy`, `list_deploys` | prod | an omitted `environment` means production |
| MCP prompt overrides | the call's `environment` | change live LLM behaviour without a deploy |
| SDK in app code | from the key prefix (`tr_dev_`, `tr_prod_`, …) | wrong key means wrong environment, or runs stuck in PENDING_VERSION |

The plugin's prod guard (hook H3) asks before the implicit-prod CLI calls above and before MCP writes aimed at prod.

## When something isn't available

| Situation | Behaviour |
|---|---|
| **Not logged in** | `search_docs` still answers. In a test with an empty profile directory (CLI 4.7.4) MCP `whoami`, `list_profiles`, `list_orgs`, `dev_server_status` and `stop_dev_server` did not answer within 60 s, so check the login with the CLI `whoami` first. Offer the resumable login (a human approves in the browser). Never create an account for the user. |
| **No Node / npx** | MCP and CLI are both down. Give static guidance plus the REST API with the secret key. Writing tasks needs Node: say so and point to https://trigger.dev/docs/quick-start. The hooks skip silently. |
| **MCP server failed to start** | Check `node --version` first: CLI 4.9.7 and later need Node.js 22.22 or later (Node 18 and 20 are end of life), and the plugin starts the server with `npx trigger.dev@latest`. Upgrade Node, or pin an older CLI on purpose; otherwise use the CLI equivalents above and the docs from the local pinned `.mdx`, then the web `.md`. |
| **Offline** | Local pinned docs and the plugin's own decisions only; say the live checks were skipped. |
| **Self-host** (`TRIGGER_API_URL` or a non-default profile URL) | CLI and MCP work through the profile. The REST base comes from `TRIGGER_API_URL`. Drop or flag cloud-only advice: API-key presets, plan limits, GitHub/Vercel integrations, private networking, billing limits. Chat agents need `OBJECT_STORE_*` for snapshots. |
| **User runs the server with `--readonly`** | Write tools are absent: use the CLI for writes (still guarded). |
| **User runs the server with `--dev-only`** | `deploy` and `list_preview_branches` are absent: use the CLI for staging and prod. |
| **SDK older than 4.8.0 (no hosted webhooks)** | Offer `npx trigger.dev@latest update`; otherwise an own route plus `tasks.trigger` with the provider event id as `idempotencyKey`. |
| **Project's CLI older than `@latest`** | Lifecycle commands go through the project's own CLI. |

## REST (callers with no Node, and polyglot backends)

| Need | Endpoint | Auth |
|---|---|---|
| Trigger a task | `POST {API_URL}/api/v1/tasks/{taskIdentifier}/trigger` with `{ "payload": …, "options": { "idempotencyKey": … } }` | `Authorization: Bearer <secret key>` |
| Runs, schedules, env vars, waitpoint tokens | management API | secret key |
| Query, health report | `/api/v1/query`, `/api/v1/reports/health` | secret key (PATs rejected) |

`{API_URL}` is `TRIGGER_API_URL` when set; otherwise the Cloud default. Templates read it from the environment and never inline it. Docs: https://trigger.dev/docs/management/overview · https://trigger.dev/docs/management/authentication · https://trigger.dev/docs/management/tasks/trigger.

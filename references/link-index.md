# Doc link index

Read with Grep for one key; never load whole. Paths are relative to `https://trigger.dev/docs/` (page URL = base + path, raw markdown = + `.md`). `L` = the first page is bundled in the SDK as `node_modules/@trigger.dev/sdk/docs/<path>.mdx` (version-pinned; wins for API shape). `since` = minimum `@trigger.dev/sdk`. Flags: `cloud` (does not apply to self-hosted), `plan` (plan-gated). Resolve with `trigger-ctx docs <topic>`.

| key | pages | L | since | flags | note |
|---|---|---|---|---|---|
| background-job; background job; background task; async work; run in background; queue a job; trigger task | tasks/overview, triggering, tasks/schemaTask, errors-retrying, idempotency, runs/max-duration | L |  |  | `maxDuration` is CPU time |
| scheduled-pipeline; scheduled; cron; schedule; recurring job; nightly; hourly; schedules.task | tasks/scheduled, limits#schedules, runs#time-to-live-ttl | L |  | plan | Free plan: no more often than hourly (`plan`) |
| fan-out-batch; fan-out; batch; batch trigger; bulk; many items; per-tenant; concurrency key | triggering, limits#batch-trigger-rate-limits, concurrency#concurrency-keys-and-per-tenant-limits, idempotency | L |  |  | batch 1,000 since 4.3.1 |
| long-workflow-waits; wait; long workflow; sleep; delay; wait.for; wait.until; durable workflow | wait, wait-for, wait-until, concurrency#short-time-based-waits-keep-their-slot, how-it-works | L |  |  | < 60 s keeps the slot; ≤ 5 s billed |
| human-in-the-loop-and-callbacks; human in the loop; approval; callback; wait token; waitpoint; external event | wait-for-token, realtime/react-hooks/use-wait-token, webhooks/waiters, webhooks/human-in-the-loop | L |  |  | webhook waiters need SDK 4.8.0 |
| progress-ui; progress; progress bar; realtime; useRealtimeRun; metadata; live updates; react hooks; streams ui | realtime/overview, runs/metadata, realtime/auth, realtime/react-hooks/subscribe, tasks/streams, realtime/react-hooks/streams, limits#realtime-connections | L |  |  | metadata 256 KB |
| heavy-compute; heavy compute; build extension; extensions; puppeteer; playwright; ffmpeg; python; native; machine; browser; media | config/extensions/overview, machines, runs/heartbeats, config/extensions/playwright, config/extensions/lightpanda, config/extensions/additionalPackages, config/extensions/audioWaveform | L |  |  | most extensions affect deployed builds only; `pythonExtension` also moves scripts in dev |
| webhook secret cli; webhooks set-secret; webhooks generate-secret; signing secret from terminal | cli-webhooks-commands, webhooks/connect | L | 4.8.3 |  | pipes or env file, never prints the secret; `--env` defaults to prod, pass `--previous-secret-ttl` in scripts |
| webhook-driven; webhook; webhooks; incoming webhook; stripe webhook; github webhook | webhooks/overview, webhooks/verification, webhooks/connect, webhooks/filters, webhooks/deliveries, idempotency, self-hosting/env/webapp#webhooks | L | 4.8.0 |  | hosted endpoints are a public beta open to every organization (the API may change before GA); your own route + `idempotency` is the stable fallback and the path below 4.8.0; self-host: off until the operator enables it |
| polyglot-caller; polyglot; python; go; ruby; php; rest api; management api; non-typescript; other language; trigger from python | management/tasks/trigger, management/runs/retrieve, management/authentication, apikeys, config/extensions/pythonExtension |  |  |  | management pages are web-only |
| ai-pipeline; ai pipeline; llm; prompts; ai sdk; structured output; ai task | tasks/schemaTask, ai/prompts, ai/observability, tasks/streams, errors-retrying | L |  |  | — |
| cost-sensitive; cost; spend; pricing; reduce cost; billing; machine size | how-to-reduce-your-spend, machines, run-usage, billing-limits, observability/query | L |  | cloud | pricing ratios on [pricing](https://trigger.dev/pricing) (`cloud`) |
| migrate-v2-v3; migrate; migration; v3; v2; upgrade; v4; breaking changes | migrating-from-v3, upgrading-packages, troubleshooting-zod | L |  |  | `/v3` import still works but will be removed |
| deploy-ci; deploy; ci; github actions; trusted publishing; github oidc deploy; environments; preview branches; skew; env vars; vercel; integration; dev branch | deployment/overview, github-actions, deployment/trusted-publishing, deploy-environment-variables, deployment/preview-branches, deployment/atomic-deployment, deployment/dev-branches, github-integration, vercel-integration | L |  | cloud | integrations `cloud`; skew protection since 4.5.12; trusted publishing (GitHub OIDC, no stored key, `--auth-method oidc`) needs CLI 4.8.4 |
| chat agent; chat agent; chat.agent; ai chat; assistant; chat transport | ai-chat/overview, ai-chat/quick-start, ai-chat/backend, ai-chat/frontend, ai-chat/lifecycle-hooks, ai-chat/reference | L | 4.5.0 |  | since 4.5.0 |
| chat: migrate route; chat migrate route; useChat route; route handler; resumable-stream | ai-chat/migrating-from-a-route-handler, ai-chat/upgrade-guide | L |  |  | — |
| chat: persistence; chat persistence; transcript storage; chat history; hydrateMessages; database persistence | ai-chat/transcript-storage, ai-chat/patterns/database-persistence, ai-chat/patterns/persistence-and-replay, ai-chat/migrating-from-hydrate-messages | L | 4.5.0 |  | self-host needs `OBJECT_STORE_*` |
| chat: approvals; chat approvals; human in the loop chat; needsApproval; chat questions; actions | ai-chat/patterns/human-in-the-loop, ai-chat/patterns/tool-permissions, ai-chat/actions, ai-chat/tools | L | 4.5.0 |  | `needsApproval` needs AI SDK ≥ 6; per-user "always allow" grants: tool-permissions (≥ 4.9.0 docs) |
| chat: server callers; AgentChat | ai-chat/server-chat, ai-chat/sessions, ai-chat/client-protocol | L | 4.5.0 |  |  |
| chat: Slack; Linear; channels; session routing; chat.event | webhooks/slack, webhooks/linear, webhooks/channels, webhooks/session-routing, self-hosting/env/webapp#webhooks | L | 4.8.0 |  | connector packages `@trigger.dev/slack`, `@trigger.dev/linear`; self-host: hosted webhooks off until the operator enables them |
| chat: fast first reply; fast first reply; head start; preload; slow first reply; fast starts | ai-chat/fast-starts | L | 4.5.0 |  | Head Start runs step 1 only |
| chat: long conversations; compaction; long conversations; prompt caching; large payloads; context window | ai-chat/compaction, ai-chat/prompt-caching, ai-chat/patterns/large-payloads, ai-chat/patterns/native-compaction | L | 4.5.0 |  | — |
| chat: resilience; chat resilience; oom; recovery boot; version upgrades; follow-mid-turn; mid-turn handover; skew protection threshold; chat error handling | ai-chat/error-handling, ai-chat/patterns/oom-resilience, ai-chat/patterns/recovery-boot, ai-chat/patterns/version-upgrades, ai-chat/patterns/mid-turn-handover, deployment/skew-protection-threshold | L | 4.5.0 |  | `versionSkew: "follow-mid-turn"` and the threshold need SDK ≥ 4.9.0 |
| chat: sub-agents/sandbox; sub-agents; sub agents; code sandbox; skills; side channels; delegation | ai-chat/patterns/sub-agents, ai-chat/patterns/code-sandbox, ai-chat/patterns/skills, ai-chat/side-channels | L | 4.5.0 |  | — |
| chat: test & ship; chat testing; mockChatAgent; chat mcp; chat changelog; test chat agent | ai-chat/testing, ai-chat/mcp, ai-chat/changelog | L | 4.5.0 |  | — |
| operations; operations; observability; query; trql; reports; health; alerts; replay; bulk actions; dashboards | observability/query, reports, observability/dashboards, troubleshooting-alerts, replaying, bulk-actions | L |  |  | — |
| tooling; mcp; mcp tools; cli; cli introduction; building with ai; skills | mcp-tools, cli-introduction, building-with-ai, skills | L |  |  | see [mcp vs cli](mcp-vs-cli.md) |
| Parallel waits are not supported | troubleshooting#parallel-waits-are-not-supported | L |  |  | TSK-01 |
| Parent finishes before children | troubleshooting#when-triggering-subtasks-the-parent-task-finishes-too-soon | L |  |  | TSK-03 |
| COULD_NOT_FIND_EXECUTOR | troubleshooting#could_not_find_executor | L |  |  | TSK-07 |
| TASK_RUN_STALLED_EXECUTING | troubleshooting#task-run-stalled-executing, runs/heartbeats | L |  |  | heartbeat interval: docs conflict (20 s vs 30 s) |
| TASK_RUN_UNCAUGHT_EXCEPTION / EventEmitter error | troubleshooting#uncaught-exceptions | L |  |  | TSK-24 |
| Runs stuck in PENDING_VERSION | troubleshooting#runs-stuck-in-pending-version | L |  |  | QUE-03, skew |
| Runs waiting in queue | troubleshooting#runs-waiting-in-queue-due-to-concurrency-limits, concurrency | L |  |  | — |
| Runs never dequeue in dev | troubleshooting#runs-never-dequeue-in-dev, deployment/dev-branches | L |  |  | second `trigger dev` |
| Billing limit reached | troubleshooting#runs-queued-because-a-billing-limit-was-reached, billing-limits | L |  | cloud | `cloud` |
| Rate limit exceeded / 429 | troubleshooting#rate-limit-exceeded, limits#rate-limits | L |  |  | 1,500 req/min API |
| resource_exhausted on deploy | troubleshooting#resource_exhausted | L |  |  | `--native-build` |
| No loader is configured for ".node" files | config/config-file#external | L |  |  | CFG-05 |
| Environment variable not found | troubleshooting#environment-variable-not-found, deploy-environment-variables | L |  |  | DEP-08 |
| Timed out / MAX_DURATION_EXCEEDED | runs/max-duration | L |  |  | CPU time; docs conflict on the default |
| OOM / crashed | machines | L |  |  | `retry.outOfMemory` |
| Run expired | runs#time-to-live-ttl | L |  |  | dev TTL 10 min |
| Idempotency returned an old run | idempotency | L |  |  | scope changed in 4.3.1 |
| Zod errors after upgrade | troubleshooting-zod | L |  |  | Zod ≥ 3.25.56 |
| Prisma errors in deploy | config/extensions/prismaExtension | L |  |  | `mode` since 4.1.1 |
| CLI version mismatch in CI | github-actions, upgrading-packages | L |  |  | MIG-08 |
| 422 after deploy (stale version) | deployment/atomic-deployment | L |  |  | DEP-06 |
| No alert received | troubleshooting-alerts#how-alerts-work | L |  |  | — |
| Swallowed errors / NestJS | troubleshooting, errors-retrying | L |  |  | TSK-08, TSK-25 |
| Webhook didn't trigger | webhooks/deliveries | L | 4.8.0 |  |  |
| ChatChunkTooLargeError | ai-chat/patterns/large-payloads | L |  |  | CHT-17 |
| Chat history gone after deploy | ai-chat/patterns/persistence-and-replay | L |  |  | CHT-20 |
| Chat first reply slow | ai-chat/fast-starts | L |  |  | — |
| Private networking connection issues | private-networking/troubleshooting | L |  | cloud plan | `cloud`, `plan` |
| input streams; streams.input; realtime input stream | realtime/backend/input-streams, tasks/streams | L | 4.4.2 |  | since 4.4.2 |
| public token from env key; createPublicToken | realtime/auth | L | 4.5.8 |  | since 4.5.8 |
| skew protection; external deployment id; --external-id | deployment/atomic-deployment, github-actions | L | 4.5.12 |  | since 4.5.12 |
| prisma mode; prismaExtension | config/extensions/prismaExtension | L | 4.1.1 |  | mode required since 4.1.1 |
| mcp tools; trigger mcp server | mcp-tools, mcp-introduction | L |  |  | tool list; always pass the environment |
| remote mcp; mcp remote; mcp.trigger.dev; mcp confirmation; confirmation link; remote mcp tools | mcp-remote, mcp-remote-tools | L |  |  | a second server with its own confirmations; see [mcp vs cli](mcp-vs-cli.md) |
| rest api; trigger over http; management api | management/overview, management/tasks/trigger, management/authentication |  |  |  | web only; Bearer secret key |
| hidden tasks; non-exported tasks | hidden-tasks | L | 4.0.0 |  | tasks no longer need to be exported |
| machines; machine presets | machines | L |  |  |  |
| named machines; machine image; custom image; system packages; sandbox | named-machines, machines | L | 4.9.5 |  | preview and enabled per organization: never the default, offer only when asked by name |
| limits; payload size; rate limits | limits | L |  |  | numbers: references/limits.md |
| dev branches; trigger dev --branch; worktrees | deployment/dev-branches | L |  |  | parallel sessions need a branch each |
| preview branches; preview deploy | deployment/preview-branches, cli-preview-archive | L |  | cloud |  |
| api keys; secret key; presets; custom access; ip allowlist; key expiry; leaked key; exposed key; key checksum | apikeys, apikeys/custom-access, apikeys/leaked-keys | L |  |  | a key found in a public GitHub repo: replace it on the leaked-keys page; every preset is on every Cloud plan; presets, custom access, saved presets and key usage are Cloud-only (self-host: unrestricted keys only); IP allowlists also work self-hosted behind a proxy that sets `X-Forwarded-For` |
| login; whoami; profiles; switch | cli-login-commands, cli-whoami-commands, cli-list-profiles-commands, cli-switch | L |  |  | resumable login: --no-browser --no-wait, then `--code <code>` (CLI 4.8.3+; the browser shows the code) |
| oidc; workload identity; aws credentials in a task; openid connect; short-lived cloud credentials; infisical | oidc, oidc/aws, oidc/anthropic, oidc/infisical, oidc/custom, oidc/azure, oidc/gcp, oidc/vault, oidc/doppler | L | 4.8.3 | cloud | no stored cloud keys; redeploy after upgrading the CLI; dev runs cannot mint tokens; `awsCredentialProvider` `sessionTags` and `infisicalAccessToken` need 4.8.4 |
| init; trigger.dev init; setup | quick-start, manual-setup, cli-init-commands | L |  |  |  |
| private networking | private-networking/overview, private-networking/aws-console-setup, private-networking/troubleshooting | L |  | cloud plan |  |
| run tests; test a task; dashboard test | run-tests | L |  |  |  |
| tasks trigger; trigger from terminal; cli trigger; smoke test a task | cli-tasks-commands | L | 4.7.5 |  | `--wait` prints output, exit 1 on failure |
| dashboards as code; query.dashboards; custom dashboard; widgets | observability/dashboards, observability/query | L | 4.7.5 |  | MCP `create_dashboard`, `set_dashboard_widgets` |
| alerts mcp; create_alert; resolve_alert; list_alerts; alert capabilities; query alert; alert on a query | troubleshooting-alerts, mcp-tools | L |  |  | MCP `list_alert_capabilities` first; alerts on a query result (4.8.1+) have no docs page; MCP `create_alert` takes `custom.query` with `query` and `signal` from 4.8.9 |
| telemetry; spanProcessors; redact telemetry; otel | ai-chat/patterns/redacting-telemetry, ai/observability, config/config-file | L | 4.7.5 |  | `telemetry.spanProcessors`; chat `telemetry` option |
| replay; bulk actions | replaying, bulk-actions, runs/bulk-actions | L |  |  |  |

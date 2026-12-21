---
name: ship
description: Deploy Trigger.dev tasks (trigger deploy) to staging, prod or a preview branch with a preflight, the right CI or integration pipeline, an explicit --env, and a verification step. Use when asked to deploy, ship or release the Trigger.dev tasks or jobs. Not for deploying the app itself to Vercel, Fly or another host.
argument-hint: "[staging|prod|preview]"
allowed-tools: Bash(trigger-ctx *) Bash(node *trigger-ctx.mjs *) Bash(node *trigger-ctx.mjs" *) Bash(git status *) Bash(git branch --show-current)
---

# Ship Trigger.dev tasks ($ARGUMENTS)

## Project facts

!`node "${CLAUDE_PLUGIN_ROOT}/scripts/trigger-ctx.mjs" detect --brief`

Read `${CLAUDE_PLUGIN_ROOT}/skills/build/scenarios/deploy-ci.md` first. Deploys touch production: the target environment is always explicit (`--env`), and a production deploy needs the user's yes in this conversation. If no environment was given, ask: staging, prod or preview.

## Steps

1. **Preflight.** Run `trigger-ctx scan --focus deploy --json`. Fix or report: version drift between `trigger.dev` and `@trigger.dev/*` (CI fails on a mismatch); imports whose extension is missing (browser, Prisma `mode` and a generate step, ffmpeg with `fluent-ffmpeg` external, Python scripts, native modules as `build.external`); `process.env.X` read under `dirs` that is not set in the target environment (`npx trigger.dev env list --env <e>`, without `--show-values`); secrets in code or payloads; a default `maxDuration`; the `--env-file` misbelief (it only hydrates the CLI process).
2. **Pipeline.** Infer from `.github/workflows` and `vercel.json`; ask once if unclear: manual CLI · GitHub Actions (trusted publishing on Cloud with CLI ≥ 4.8.4: `id-token: write` and `deploy --auth-method oidc --native-build --env <e>`, no stored key; otherwise a `TRIGGER_ACCESS_TOKEN` per environment; deploy through the devDependency script, `--external-id` with the commit sha and the PR head sha on pull requests, a preview workflow listening for `opened, synchronize, reopened, closed`) · GitHub integration (config path when there is more than one config, a pre-build step for Prisma generate) · Vercel integration (needs the GitHub integration; remove `syncVercelEnvVars`; since 4.9.9 it no longer sets or replaces `TRIGGER_SECRET_KEY`, so an app that triggers tasks needs a scoped key per matching Vercel environment, set by hand and the app redeployed before the old key is revoked: `vercel-integration`) · preview branches (the integration **or** Actions, never both). Integrations and key presets are Cloud features: skip them on a self-hosted target.
3. **Version skew.** If the app is deployed separately from the tasks, set `TRIGGER_EXTERNAL_DEPLOYMENT_ID` or `configure({ externalDeploymentId })`. Watch for `paths:` filters, two apps sharing a project, and a stale `TRIGGER_VERSION`.
4. **Deploy** with the project's own CLI and an explicit environment: `pnpm exec trigger deploy --env <e>` (or `--prod`; or `npx trigger deploy --env <e>`). With a `TRIGGER_ACCESS_TOKEN` that is an environment key, an omitted `--env` targets that key's environment, so still write it. Run `--dry-run` first when extensions changed; in CI `trigger build` (CLI ≥ 4.9.8) proves the branch bundles and indexes with no login or key. Deploy reads only the variables marked available in builds and prints how many it skipped, so a missing build-time variable is a setting to check (`deploy-ci` card). On `resource_exhausted` retry with `--native-build`. A deploy that warns its CLI version will soon stop being supported (4.8.10+, never blocks) means update the CLI first (`npx trigger.dev@latest update`), ask before running it.
5. **Verify.** MCP `list_deploys` (explicit environment) shows the new version; `get_current_worker` in that environment lists the tasks; optionally a smoke `trigger_task` in staging (ask first); `get_report` (health) for that environment. Show the version and the dashboard link. If anything could not be checked, say UNVERIFIED and why.
6. **Runtime updates need a redeploy.** A deployed task keeps the Node runtime and CA trust store it was built with. After a Trigger.dev security release (for example 4.9.10: Node.js 26.15.1 for `node-26`, a critical `JSON.parse()` fix; 4.9.6: Node.js 22.24.0, 24.24.0 and 26.15.0, and the default `node` runtime moves to 24.24.0; 4.9.4: Bun 1.4.5 for `bun-1.4`; 4.8.5: Node 22, 24 and 26 security patches for HTTP/2 and TLS, which existing deployments keep missing until a redeploy; 4.7.6: removed CA roots), redeploying on the newest CLI is what picks them up, except on a custom `image.base`/`image.buildBase` (self-host `DEPLOY_BUILD_BASE_IMAGES`): from 4.8.1 such a stage keeps the image's own trust store, so patching the image is the owner's job (`self-hosting/overview`). Mention it when the last deploy predates the release in question.
7. **Rollback** is `promote <previous version> --env <e>`. If the project has chat agents, warn that the chat transcript format is roll-forward only.

## Human gates (name them, don't work around them)

API key creation (shown once), adding a GitHub secret, trusting a repository for trusted publishing (dashboard > Security), the GitHub App or Vercel OAuth, dashboard build settings, billing limits.

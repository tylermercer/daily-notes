# AGENTS.md

## Verifying Work

Before finishing a change, run:

1. `pnpm check`: generates the Worker types (`pnpm types`) and type checks the project with `astro check`.
2. `pnpm test`: the unit tests.
3. `pnpm build`: then look at the built HTML in `dist/` for pages the change affects.

Secrets the Worker reads are listed, with placeholder values, in `example.dev.vars`; add new ones there, since `pnpm types` generates the `Env` type from it.

## Environments

`src/utils/env.ts` says where the code is running: `appMode` is `local` (`astro dev`), `claude` (a build with `CLAUDE_ENV=true`), `pr` (a pull request's preview deploy, built with `IS_PR_DEPLOY=true`) or `production`, and `isLocalDev`, `isClaudeEnv`, `isPrDeploy` and `isProduction` are shorthands. Use them rather than reading env vars directly. In `astro.config.mjs`, use `src/utils/buildEnv.ts` instead: the `astro:env` modules that `env.ts` reads don't exist while the config loads. Environment variables are declared in `env.schema` in `astro.config.mjs`.

## CI and Deploys

`.github/workflows/prod.yml` deploys each push to `main` to production, after `pnpm check` and `pnpm test` pass. It also runs daily at 15:00 UTC, so each note is published once its date arrives, and it encrypts the built site with staticrypt (`pnpm encrypt`) before deploying `encrypted/dist`.

`.github/workflows/pr-deploy.yml` runs the same checks on each pull request, builds it with `IS_PR_DEPLOY=true`, deploys it as a Workers Preview named after the branch (`wrangler preview --name`), and comments the preview URL on the PR. Use `wrangler preview`, not `wrangler versions upload --preview-alias`, which a Worker-scoped API token can't run. PR previews are built from the demo content (`src/content-demo`), unencrypted, as Previews of the demo site's Worker (`wrangler-demo.jsonc`), so the real notes stay private. `.github/workflows/demo.yml` deploys that demo site from `main`.

## Known Gotchas

- **There's no Cloudflare adapter**, because every page is static. Recent versions of `@astrojs/cloudflare` (14.4, for one) write `.wrangler/deploy/config.json`, which makes a plain `wrangler deploy` upload the adapter's own build output, the unencrypted notes, instead of the `encrypted/dist` that `wrangler.jsonc` names. Before adding the adapter (for a server-rendered route, say), change how production encrypts and deploys, and check with `wrangler deploy --dry-run` which folder it reads.

## Astroflare

This site was made from the [Astroflare](https://github.com/tylermercer/astro-cloudflare-starter) template. `astroflare.json` records which of the template's upgrade recipes the site has.

- **To bring in features added to Astroflare since:** follow `upgrades/README.md` in the template repo.
- **To remove a feature that came from Astroflare:** follow "Removing a feature" in that same file, and mark the feature's recipe `declined` in `astroflare.json` so a later upgrade doesn't add it back.

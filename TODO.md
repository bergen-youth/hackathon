# TODO

Work for later. Add new items under the right heading. When an item is done, delete it; git history
keeps the record.

## Stop depending on the private `dev` CLI

`dev` is the previous maintainer's internal devops tool. It is not public, it is not installed here,
and nothing in this repo says where to get it. These parts of the repo still call it.

### 1. Make `npm run test:unit` and `npm run check` work without `dev`

`test:unit` is `dev ci step ci-test vitest`, and `check` runs `test:unit`, so both fail without
`dev`. Change it in `package.json`:

```diff
- "test:unit": "dev ci step ci-test vitest",
+ "test:unit": "vitest run",
```

`npm run check` will then work once item 1b is also done. Until both land, run these instead:

| Script              | Run instead                                                                                                                   |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `npm run test:unit` | `npx vitest run`                                                                                                              |
| `npm run check`     | `npx svelte-kit sync && npx svelte-check --tsconfig ./tsconfig.json && npm run check:e2e && npx vitest run` (no lint, see 1b) |

`ci/build.slow.sh` fails any `package.json` without `dev ci step ci-test`, so this change and
item 2 belong in the same PR.

### 1b. Make `npm run lint` work without `dev`

`eslint.config.js` runs `dev ci template eslint/eslint.p10.js` when it loads, to find a shared
"Power-of-Ten" rule set that lives in the private devops repo. Without `dev`, ESLint stops with
`Error: spawnSync dev ENOENT` before linting anything, so `npm run lint` and `npm run check` both
fail.

The P10 rules are spread into four places in the config (`p10Typed`, `p10Svelte`, and `p10Tests`
on `p10TestFiles`). Either:

- **Drop them:** delete the `execFileSync`/`import` block and the four spreads. Linting falls back to
  the repo's own rules (`@eslint/js` recommended, TypeScript, Svelte, Prettier).
- **Recreate a few:** add the rules that matter (for example `max-lines-per-function`,
  `complexity`, `max-depth`) inline in `eslint.config.js`. We can't see the original file, so
  this is guesswork.

There is no `npm run lint` substitute until then. `svelte-check` and `check:e2e` still type-check
everything.

### 2. Replace `ci/build.slow.sh` with a GitHub Actions workflow

`ci/build.slow.sh` was this repo's pull-request CI. The previous maintainer's own CI fleet ran it
(not GitHub Actions) on every PR head commit and posted the result as a `ci` commit status that the
merge queue required. That system does not run on `bergen-youth/hackathon`, so **PRs here get no
checks today**. Only `.github/workflows/deploy.yml` runs, and it runs after the merge.

What the script did, in order:

| Step                           | What it did                                                                                                                                                                                                                                                                                                     | Needs `dev`? | Keep?                                                                            |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | -------------------------------------------------------------------------------- |
| `dev ci lockfile-only`         | If the diff changed only `package-lock.json` (or only `overrides` in `package.json`), ran `npm ci` + `npm run build` and stopped                                                                                                                                                                                | yes          | Optional shortcut; skip it                                                       |
| `dev ci step codegen`          | Lints of generated API client code; reported "not run" here because there is no `.api/config.pkl`                                                                                                                                                                                                               | yes          | No, this repo has no codegen                                                     |
| grep for `dev ci step ci-test` | Failed the build if `package.json` didn't run tests through the `dev` test-health helper                                                                                                                                                                                                                        | no           | No, delete it                                                                    |
| `npm ci`                       | Clean install from the lockfile                                                                                                                                                                                                                                                                                 | no           | **Yes**                                                                          |
| `dev ci step ci-test-suite`    | Tested the `dev` test helper itself                                                                                                                                                                                                                                                                             | yes          | No                                                                               |
| `npm run check`                | **The real gate:** svelte-check, Playwright tsconfig type check, `eslint --max-warnings 0`, Vitest. Through the helper it also wrote JUnit reports to `ci-test-reports/`, skipped quarantined specs, and reran each failed spec once (one that passed the second time was a "flake" and did not fail the build) | partly       | **Yes**, once item 1 is done                                                     |
| `dev ci step check-lint-style` | Advisory only: style ESLint rules (`prefer-const`, `no-var`, `max-lines-per-function`); never failed the build                                                                                                                                                                                                  | yes          | Optional                                                                         |
| `dev ci step sveltekit`        | Advisory Prettier check (never failed), then the **`svelte-vitals` gate** (correctness, security and a11y rules, set in `svelte-vitals.config.js`), then **`npm run build`**                                                                                                                                    | yes          | **Yes**: `npm run format:check` (advisory), `npx svelte-vitals`, `npm run build` |

The replacement is a `.github/workflows/ci.yml` on `pull_request` and on `push` to `main`. It should
use Node from `.nvmrc`, run `npm ci`, `npm run check`, `npx svelte-vitals` and `npm run build`, and
run `npm run format:check` with `continue-on-error: true`. Then delete `ci/build.slow.sh`, fix the
comment in `svelte-vitals.config.js` that points to it, and consider making the new check required
under branch protection on `main`.

Check before relying on it: the script ran `svelte-vitals` through `dev`, which gated only on _new_
findings. Run `npx svelte-vitals` once by hand to see whether `main` already has findings that
would fail it.

### 3. Decide what to do with the visual regression tests (`npm run visual:*`)

`visual:capture` and `visual:compare` are `dev visual capture|compare`, a **Playwright
visual-regression ("visual parity") harness** that lives inside `dev`, not in this repo. They
screenshot every page and diff two sets of screenshots, for example before and after a CSS change.

This repo has only the app-specific half, in `playwright/visual/`:

- `app.ts` works out the page list from `src/routes`; every route is prerendered, so all of them
  are covered. It also sets the viewports (phone 375×812, tablet 768×1024, desktop 1920×1080) and
  two themes, which render the same because the site has no dark mode.
- `app.test.ts` has unit tests for that logic, and they run with Vitest today.
- The harness seeds `Math.random` so the shuffled photo and video galleries come out in the same
  order every time.

`@playwright/test` is installed, but there is no `playwright.config.ts` and no spec that takes
screenshots. Options:

- **Rebuild a small version:** add a `playwright.config.ts` and one spec that loops over the
  routes and viewports in `app.ts` and calls `expect(page).toHaveScreenshot()`. Seed
  `Math.random` with `page.addInitScript`, and commit baselines in a CI-like environment so the
  fonts match.
- **Drop it:** remove the two `visual:*` scripts, `playwright/visual/`, the `APP_MARKER` comment
  in `src/app.html`, and the `playwright/visual/**` entry in `vite.config.ts`'s `test.include`.
  Keep `@playwright/test` only if something else uses it.

### 4. Clean up other references to `dev` and the old fleet

Do this after the items above. The comments that still assume `dev` exists are listed below.

Several comments in `wrangler.toml`, `ci/build.slow.sh`, `playwright/visual/README.md` and
`src/routes/_internal_/version/+server.ts` mention `dev release`, `dev obs`, `dev repo copies`,
ISS-numbers and `mbryzek/*` repos. None of that applies to this fork. Rewrite the comments once
items 1 to 3 are done.

## Dependencies

### 5. Look at the `npm audit` warnings

`npm ci` on 2026-12-09 reported 14 vulnerabilities (1 critical, 4 high, 9 moderate) in:
`@sveltejs/kit` (high), `@sveltejs/adapter-cloudflare` (moderate), `ws` (high), `cross-spawn`
(critical) and `minimatch` (moderate). All of these are dev and build dependencies. The deployed
site is prerendered HTML plus a tiny Worker, so the real exposure is small, but bumping
`@sveltejs/kit` and the adapter is worth doing. Run `npm audit` for details. Don't use
`npm audit fix --force`: it can jump major versions.

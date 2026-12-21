# Stellaroid Earn Maintenance

Use this runbook to keep the project credible after the event. Evidence matters more than optimistic status labels.

## Weekly Smoke Check

Run from the repo root:

```powershell
git status --short --branch
```

Frontend checks:

```powershell
cd frontend
npm run lint
npm run build
npm run test:e2e
```

Live canonical checks:

```powershell
Invoke-WebRequest -Uri "https://stellaroid.tech/" -Method Get -TimeoutSec 30
Invoke-WebRequest -Uri "https://stellaroid.tech/status" -Method Get -TimeoutSec 30
Invoke-WebRequest -Uri "https://stellaroid.tech/api/health" -Method Get -TimeoutSec 30
Invoke-WebRequest -Uri "https://stellaroid.tech/sitemap.xml" -Method Get -TimeoutSec 30
```

Proof sample checks:

```powershell
Invoke-WebRequest -Uri "https://stellaroid.tech/proof/c02ce1602d5bbb6ddfe93c6603d7f4e3dae3b2fb571ea4e70669ccd5a359aea3" -Method Get -TimeoutSec 30
Invoke-WebRequest -Uri "https://stellaroid.tech/proof/c02ce1602d5bbb6ddfe93c6603d7f4e3dae3b2fb571ea4e70669ccd5a359aea3/opengraph-image" -Method Get -TimeoutSec 30
Invoke-WebRequest -Uri "https://stellar.expert/explorer/testnet/contract/CAD6C24POQGRYXMBNBEGVDHUROF5ZC37XRDC6NCVILTXWMYJIBMISZCV" -Method Get -TimeoutSec 30
```

## Domain Continuity Check

Public docs now use `https://stellaroid.tech` as the canonical live URL. Recheck DNS and redirects during monthly review or after registrar changes:

```powershell
nslookup -type=NS stellaroid.tech 8.8.8.8
nslookup -type=A stellaroid.tech 8.8.8.8
nslookup -type=CNAME www.stellaroid.tech 8.8.8.8
nslookup -type=CNAME earn.stellaroid.tech 8.8.8.8
npx vercel domains inspect stellaroid.tech
npx vercel domains inspect www.stellaroid.tech
npx vercel domains inspect earn.stellaroid.tech
```

Then verify HTTP:

```powershell
Invoke-WebRequest -Uri "https://stellaroid.tech/" -Method Get -TimeoutSec 30
Invoke-WebRequest -Uri "https://www.stellaroid.tech/" -Method Get -MaximumRedirection 0 -TimeoutSec 30
Invoke-WebRequest -Uri "https://earn.stellaroid.tech/" -Method Get -MaximumRedirection 0 -TimeoutSec 30
```

Pass criteria are in `docs/operations/release-and-deployment.md`.

The Vercel fallback alias may still exist for recovery checks, but it should not be used as the public demo URL.

## Release Discipline

- Run lint, build, E2E, and `git diff --check` before any checkpoint commit.
- Keep pruned scratch research and staging artifacts out of canonical claims unless citations are normalized and claims are reverified.
- Never paste raw secrets into issues, commits, docs, or chat.
- Keep generated Playwright artifacts out of git.
- Commit only when the user explicitly asks for a checkpoint commit.
- Push only when the user explicitly asks for a push.

## Held Dependency Majors

### Temporary Next lint glob adapter

The pinned `@next/eslint-plugin-next@16.3.8` uses the private adapter in
[`frontend/tools/next-lint-glob`](frontend/tools/next-lint-glob/README.md) for its
directory-root lookup. This removes its unpatched Braces dependency chain.
The override targets that exact plugin version; framework versions and wallet
cryptography are unchanged. `npm run lint` first runs seven compatibility and
input-limit tests against the actual installed plugin. Those tests also detect
an upgrade that bypasses the reviewed adapter.

When upgrading Next or its lint plugin, review the dependency use and run
`npm run test:lint-deps`, `npm run lint`, and the normal frontend checks.
Remove this adapter once upstream drops the vulnerable chain. Do not replace
it with a raw `tinyglobby` alias: literal-directory and recursive-root behavior
differs. Supported patterns and explicit restrictions are in the adapter README.

The subsequent 2026-10-17 wallet remediation removes the broad wallet kit and
its unused HOT/NEAR/Elliptic chain. Full and production npm audits report zero
findings. Six direct wallet integrations retain existing session keys and
wallet coverage, with a local chooser and signed-envelope validation. See the
[integration notes](docs/reference/extension-wallets.md) for API, license,
verification, and manual-extension limitations. Keep `npm run test:wallets`
in the existing Frontend CI workflow; no extra workflow is required.

### Ecosystem version holds

Four dependencies are deliberately held back because the surrounding ecosystem, CI toolchain, or parked wallet integration cannot safely take them yet. Each hold is encoded as a version-scoped `ignore` entry in [`.github/dependabot.yml`](.github/dependabot.yml), so Dependabot stops re-proposing them. Without the holds the grouped PR fails CI, which is what happened in #108 (majors), #119 (minor/patch), #258 (`soroban-sdk` 30.0.0), and #261 (`@lobstrco/signer-extension-api` 3.0.0).

| Package | Held at | Blocked version | Blocker |
| --- | --- | --- | --- |
| `typescript` | `^6.0.3` | `7.x` | `typescript-eslint` 8.65.0, bundled by `eslint-config-next` 16, does not support the TS 7.0 native compiler |
| `eslint` | `^9.39.5` | `10.x` | `eslint-plugin-react` 7.37.5, bundled by `eslint-config-next` 16, still calls the removed `context.getFilename()` |
| `@lobstrco/signer-extension-api` | `2.0.0` | `>= 3.0.0` | v3 breaks the extension bridge protocol (origin-scoped connection refs replacing pairing keys, `Error` rejections, new `exports` map); repo is parked and real extension prompts are not verified in CI |
| `soroban-sdk` | `27.x` | `>= 28.0.0` | Repo is parked and deployed WASM reproduces from tag `v3.0.0`; `contract-ci.yml` uses `cargo build --target wasm32v1-none --release --locked` instead of `stellar-cli` v30.0.0+ |

The `@modelcontextprotocol/sdk` hold added 2026-07-29 is gone. `mcp-handler` 2.x peers on `@modelcontextprotocol/server` ^2 instead of an exact SDK 1.26.0 pin, so that ignore was removed when the npm-major migration landed.

### TypeScript 7.x

`@typescript-eslint/typescript-estree` (via `typescript-eslint` 8.65.0) declares:

```
SUPPORTED_TYPESCRIPT_VERSIONS = '>=4.8.4 <6.1.0'
```

TypeScript 7.0.2 falls outside that range, and the version guard reports:

```
ERROR: You are currently running a version of TypeScript which is not officially
supported by @typescript-eslint/typescript-estree.
* Supported TypeScript versions: >=4.8.4 <6.1.0
* Your TypeScript version: 7.0.2
```

The guard throws when its unsupported-version behavior is `error` and warns otherwise, so the practical result ranges from a hard lint failure to an unsupported-parser warning depending on configuration. Either way TS 7 is outside the supported range.

### ESLint 10.x

`eslint-plugin-react` 7.37.5 still calls `context.getFilename()`, which ESLint 10 removed:

- `lib/util/version.js:31` — `contextOrFilename.getFilename()`, the shared React-version detection helper imported by 10 rules
- `lib/rules/jsx-filename-extension.js:64` — `context.getFilename()`

Because the helper in `lib/util/version.js` is shared, the breakage is not limited to a single rule.

### Why version-scoped, not `update-types`

The ignores name the narrowest range that actually breaks (`versions: ["7.x"]`, `versions: ["10.x"]`) rather than using `update-types: [version-update:semver-major]`. A blanket major ignore would also suppress a future TypeScript 8 or ESLint 11 that may well be fine, and would not have caught #119 at all — that was a *minor* bump inside the `npm-minor-patch` group, which no major-scoped rule would touch.

The `typescript` and `eslint` holds self-expire, because they name a single major line.

### Known tradeoff: security updates are also suppressed

A `versions:` ignore suppresses **all** Dependabot updates matching that range, including security updates. Automated security fixes are enabled on this repo, so a CVE fixed only in a held range (`typescript` 7.x, `eslint` 10.x, `@lobstrco/signer-extension-api` >= 3.0.0, or `soroban-sdk` >= 28.0.0) would not raise a PR automatically. This is an accepted tradeoff while the project is parked, recorded here and in `.github/dependabot.yml` rather than left silent. Check advisories for each manually during the monthly review while the holds stand.

`typescript` and `eslint` are `devDependencies`. `@lobstrco/signer-extension-api` and `soroban-sdk` are runtime dependencies held to prevent breaking protocol/build regressions in this parked repository (checked on 2026-12-20: zero active advisories affect the pinned versions).

### Revisit (noted 2026-07-29, MCP hold dropped 2026-08-26, parked holds added 2026-12-20)

Re-test and remove the corresponding `ignore` entry when the upstream unblocks:

- `typescript-eslint` ships TypeScript 7 support (watch its `SUPPORTED_TYPESCRIPT_VERSIONS` range).
- `eslint-plugin-react` ships an ESLint 10 compatible release that drops `context.getFilename()`.
- `@lobstrco/signer-extension-api` v3+ is adapted in `frontend/src/lib/wallet/extension-adapters.ts` and manually verified against the real LOBSTR extension.
- `.github/workflows/contract-ci.yml` is migrated to `stellar contract build` using `stellar-cli` v30+ (and contract verification expectations are reviewed).

Verify with `npm run lint` and `npm run build` in `frontend/` before dropping a frontend hold, and `cargo test` plus Contract CI before dropping the `soroban-sdk` hold.

## Monthly Product Review

Answer these in a short issue or note:

- Is https://stellaroid.tech still live?
- Is the verified proof page still readable without a wallet?
- Are issuer pending/approved/locked states clear?
- Can the employer flow still start from a proof page?
- Do `www.stellaroid.tech` and `earn.stellaroid.tech` still redirect to the apex URL?
- Can either remaining hold in "Held Dependency Majors" be unblocked yet, and are there open advisories against `typescript` 7.x or `eslint` 10.x that the version-scoped ignores would be hiding?
- What is the next single feature that makes this more useful to a real issuer or employer?

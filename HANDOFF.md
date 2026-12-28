# Handoff

State of this repository refreshed on **2026-10-17**, with the August closeout preserved below so anyone picking it up cold can distinguish current checks from historical evidence.

**The project is finished and parked.** Do not restart build work here. Read this file before proposing changes.

Current Windows checkout (2026-12-27): `K:\Hackathon-Codes\Hackathon-Stellaroid_Earn`.

---

## Maintenance check (2026-10-17)

The checkout was still on C: during this maintenance pass. The project remains parked and the submitted cycle remains closed.

- At the start of this maintenance pass, `main` matched `origin/main` at `c1c7476`; `staging` and `august-monthly-builder` each differed from `main` in two files. These are pre-publication observations; verify current branch parity from the remote refs after publishing and synchronizing the checkpoint.
- Local checks passed: 120 frontend unit tests, 15 contract tests, five QA-tooling tests, ESLint, TypeScript, and all 45 Playwright end-to-end tests (zero failures or retries). After the advisory fix below, the build, ESLint, TypeScript, all 120 frontend unit tests, seven lint-adapter tests, and all 45 browser tests passed again.
- The initial production build failed because installed dependencies contained files filled with NUL bytes (194 in the initial scan, 340 in the expanded scan). Reinstalling 818 packages from the existing lockfile with npm 11.11.0 and `npm ci --ignore-scripts` repaired the installed tree. The full scan found zero wholly NUL-filled files among 95,707 files and all 1,752 package JSON files parsed. Source manifests and lockfiles stayed unchanged. The production build passed with 49 pages; existing Satori `z-index` warnings remain.
- The initial recovery preserved dependency versions and left five high development-tool findings plus 14 low wallet-chain findings. The pinned Next ESLint plugin's glob chain was replaced with a private, tested `tinyglobby` adapter. The subsequent wallet cleanup replaces the broad kit with six direct integrations, removing the unused HOT/NEAR/Elliptic chain. Full and production npm audits now report zero findings after a clean npm 11.11.0 scriptless install. All retained dependency paths keep their prior versions. The wallet cleanup passes 140 frontend unit tests, seven lint-adapter tests, TypeScript, ESLint, a 49-page production build, all 45 existing application browser tests, and seven dedicated browser tests against the real chooser with injected extension doubles. Real extension prompts are not manually verified. See the [security checklist](docs/reference/security.md), [wallet integration notes](docs/reference/extension-wallets.md), and [lint adapter scope](frontend/tools/next-lint-glob/README.md).
- Local browser verification reuses existing Chromium 156.0.8078.4 through an ignored, machine-local override: from `frontend`, run `npm run test:e2e -- --config '../output/playwright/repo-health.config.ts' --workers=1`. The exact bundled browser revision 1243 was absent, so this run does not establish parity with Playwright's bundled Chromium; no browser binary was installed.
- Public home and `/status` routes on the apex, `beta`, `v3`, and `v4` returned HTTP 200. `/api/mcp` HEAD returned 204. The sample proof and testnet contract read succeeded; desktop and mobile smoke checks found no page errors or horizontal overflow.
- Current wallet evidence remains 62 testnet wallet accounts: 30 independent participant wallets plus 32 QA accounts operated by the project owner. Testnet assets have no monetary value.

## Historical closeout (2026-08-29)

Verified against the remote on 2026-08-29 after the `v4` mapping, DNS, and branch-parity checks finished:

| Check | State |
| --- | --- |
| Open pull requests | none. Dependabot #192 and ImgBot #193 were closed unmerged |
| `main` vs `august-monthly-builder` | tree-identical; verified from remote tree hashes on 2026-08-29 |
| `staging` | tree-identical with `main`. `staging` is protected, so sync through a PR. Squash of `main` into `staging` goes dirty because `staging` keeps merge-commit history |
| `july-monthly-builder` | frozen read-only archive at `baeec6fb`; never sync it |
| Working tree | clean |
| CodeQL open alerts | 0 |
| Dependabot open alerts | 0 |
| npm audit | 0 moderate/high; 23 low findings in the wallet kit's transitive `elliptic` chain |
| Tests | 12 contract, 99 frontend unit, 42 end-to-end, all green |
| Production routes | `stellaroid.tech`, `beta.`, `v3.`, and `v4.` all 200 |
| Latest release | `v3.2.0`, 13 campaign assets attached |

The Rise In Level 5 (Blue Belt) cycle was **submitted on 2026-07-31**. That cycle is closed. Do not reopen its work items.

---

## Invariants to preserve

**Branch parity.** The intended state is for `main`, `staging`, and `august-monthly-builder` to stay tree-identical. The October check found two files of drift from PRs #230 and #231. A read-only merge check found that merging `main` into either branch would be conflict-free. Before any authorized synchronization, inspect the branch diff and preserve local changes and stashes. Use a separate worktree or a clean branch and a normal merge, then review and test the result. `staging` is protected and requires a PR with a merge commit rather than a squash. Obtain explicit authorization before any commit or push; never use a hard reset as a routine synchronization step.

**Branches.** `main` and `staging` are live. `august-monthly-builder` tracks them. `july-monthly-builder`, `june-monthly-builder`, and the April archive (`april-bootcamp-and-monthly-builder`) are **read-only archives, never sync them**. `docs-onchain-user-verification` holds planning notes that were deliberately kept off `main`; leave it alone. Delete feature branches after merge.

**Testnet only.** Every deployment, transaction, and money claim in this project is Stellar testnet with no monetary value. Never remove that qualifier from copy, and never deploy to mainnet.

**Contract verification targets the tag, not the branch.** The deployed WASM reproduces from tag `v3.0.0`, not from `main`. See `docs/operations/contract-verification.md`. Do not "fix" a `main` rebuild mismatch; it is expected.

---

## Traps that will recur

1. **An ambient `GH_TOKEN` can silently select the work account even after `gh auth switch`.** Before personal-repository mutations, verify `gh api user --jq .login`. In PowerShell, pin the stored personal credential for that process with `$env:GH_TOKEN = gh auth token --hostname github.com --user Iron-Mark`; never print the token.
2. **A contract release workflow publishes a tag right after any manual release and steals the "Latest" badge**, so visitors land on a build artifact instead of the product release. Fix: `gh release edit v3.2.0 --latest`.
3. **A red weekly CI run after a quiet period is usually drift, not a regression.** The weekly contract verification runs on **`windows-latest` deliberately**: the build is host-dependent and the deploy happened on Windows. Do not "simplify" it to Ubuntu; it will fail and that failure is not a bug.
4. **Do not let generic `HEAD /api/mcp` requests enter the MCP GET transport.** Keep the route's explicit `204` HEAD handler; otherwise platform probes can hold a function open until Vercel times it out.
5. **Satori (the Open Graph image renderer) paints absolutely positioned pattern elements *above* later siblings.** Background patterns must go on the root element, never as an overlay div. Documented in `frontend/src/lib/og-chrome.tsx`.
6. **`main`'s history was rebased once** (2026-07-30). If a stale local clone conflicts on every file, inspect its divergence and preserve local branches, stashes, and working changes before reconciliation. Use a separate clean worktree to inspect the remote state; do not discard local work with a hard reset.
7. **Dependabot lockfiles require the npm version pinned in `frontend-ci.yml`.** Older npm releases can reject the bot's optional peer layout as out of sync before any project check runs. Keep the workflow's exact npm pin aligned with locally verified lockfile generation.
8. **Historical Windows install trap:** the former wallet kit brought a nested Trezor package with a Unix-only install hook. The direct-wallet cleanup removes that dependency. The October local verification used `npm ci --ignore-scripts` followed by explicit lint, unit, build, and browser checks; Linux CI retains normal `npm ci`.
9. **Keep both `brace-expansion` override lines patched.** `minimatch@3` requires `brace-expansion` 1.1.18 or newer and `minimatch@10` requires 5.0.9 or newer. Removing either override reopens a high-severity denial-of-service advisory.

---

## Where the assets live

**In the repository** (`images/`): product screenshots, the README banner, and the proof-to-payment flow diagram.

Banner versioning is by filename:

- `images/github-social-card-v1.svg` — archived original artwork
- `images/github-social-card-v2.png` — current campaign banner
- `images/github-social-card.png` — stable pointer consumed by `README.md` and the GitHub social preview, mirroring the newest version

To cut a v3: render from the campaign kit, commit it as `-v3`, then copy it over `images/github-social-card.png`. Do **not** regenerate the banner from the SVG; `scripts/capture-readme-screenshots.ts` explains why.

**In `assets/campaign/`**: the full campaign kit, 13 boards covering launch, landscape, square, story, a GIF teaser, and the 2-minute live-site promotional walkthrough with voice-over (`stellaroid-promotional-demo.mp4` plus `promo-*.png` stills), with a README explaining each set and the posting rules. Committed so the kit is not dependent on the release page surviving. The same files are also attached to the v3.2.0 release for download without cloning.

**In `demo/walkthroughs/`**: Phase 2 and 3 QA recordings from the 2026-08 pass. Not for posting. The posting cut is the campaign mp4.

---

## What remains

The product is parked. Infrastructure closeout is complete. Only the distribution items below remain.

### Infrastructure closeout

- [x] Map `v4.stellaroid.tech` to `august-monthly-builder` in Vercel and add the `v4` CNAME at the DNS host (same target as `v3`). Both public DNS resolvers and the `/` and `/status` routes were verified on 2026-08-29.

### After the August docs PR merges

- [x] Lock `july-monthly-builder` as a read-only archive, the same GitHub lock used for `june-monthly-builder`.
- [x] Fast-forward `august-monthly-builder` from `main`.

### Distribution, the only items with real upside

- [ ] Post the Discord showcase. Attach one opener (the GIF teaser autoplays; the hero board is the static alternative) and keep the other boards for thread replies.
- [ ] LinkedIn post. Attach the square image and put the link in the first comment, otherwise LinkedIn renders its own card instead of the image.
- [ ] Instagram and Facebook. The four squares work as a carousel in the order general, employer, bootcamps, graduates; the story format has safe-zone padding for the profile chip and reply bar.

### Evidence polish, optional and cosmetic

- [x] One manual `link_payment` from a fresh Friendbot-funded testnet wallet (not a QA key, not `demo-employer`). 1 testnet XLM (`10000000` stroops, no monetary value) to the sample verified credential owner `GALGZZRXRB5SIBGT62OZDA7BMPC4YUZDECHVHGWOAMXIMNLTZGFGTLMN` against hash `c02ce1602d5bbb6ddfe93c6603d7f4e3dae3b2fb571ea4e70669ccd5a359aea3`. Tx `7173ace84a571b862b5a8684aa6342dfd8cb9ba4f1ab8381111bb08216d348c7` (ledger 4353114). The live `/status#metrics` Payments tile reads 1. Recaptured as `images/status-onchain-metrics.png`. Do not touch opportunity #1.
- [x] Vercel Web Analytics recapture for production, trailing 12 months as of 2026-08-27: **382 visitors, 1,682 page views**. Monthly bounce rate is not in the analytics API; the 30 July 2026 dashboard read was 56%. The Vercel dashboard UI requires a login this environment does not have, so the committed boards are API snapshots, labelled as such, not dashboard chrome: `images/vercel-web-analytics-overview.png`, `images/vercel-web-analytics-pages.png`, `images/vercel-web-analytics-referrers.png`, `images/vercel-web-analytics-geo-devices.png`. Linked from `docs/operations/submission-evidence.md`.
- [x] August 2026 QA wave: 8 Friendbot-funded Stellar testnet wallets I operate (`qa-aug-01` through `qa-aug-08`), each with a real public transaction. Logged in `docs/operations/guided-qa-wave-2026-08.md`. Combined wallet figure is now 62 testnet wallet accounts (30 independent participants plus 32 QA accounts I operate). Opportunity `#1` was not touched.
- [x] Recaptured `assets/campaign/v320-receipts.png` from the current template so the posting board shows 62 wallet accounts (30 independent plus 32 QA I operate), not the July 54 snapshot.

### Completed

Submission, `v3.2.0` release, the case study at `/case-study`, the campaign kit, unified Open Graph cards, README visuals, the banner archive scheme, the GitHub social preview upload, the repository parking pass, the live `link_payment` evidence recapture, the August analytics API snapshot, the README campaign walkthrough (#201), the August QA wave (#202), and the `v4` showcase mapping and DNS closeout are all done. Combined coverage is 62 testnet wallet accounts (30 independent participants plus 32 QA accounts I operate). `main`, `staging`, and `august-monthly-builder` were tree-identical after the August promotion; the October maintenance check above records subsequent drift. July is a locked read-only archive at `baeec6fb`. Leftover PRs #183 and #182 were closed as superseded by #191. Never sync July.

---

## Orientation for a new agent

Read in this order:

1. `README.md` — what the product is, with the flow diagram
2. `AGENTS.md` — repository conventions and commands (`CLAUDE.md` is a compatibility pointer)
3. `docs/operations/submission-evidence.md` — the reviewer-facing evidence index
4. `docs/reference/security.md` — every security control and every alert ever triaged
5. `docs/operations/contract-verification.md` — how to reproduce the deployed WASM yourself
6. `stellaroid.tech/case-study` — how the system was built, verified, and corrected

**One standing rule that governs all writing here:** every claim must be checkable, and where a number needs context it carries that context inline rather than in a footnote. The testnet wallet figure of 62 always appears beside its split of 30 independent participants plus 32 QA accounts I operate. A prior snapshot was 54 (30 independent plus 24 QA). Preserve that pattern in anything you write.

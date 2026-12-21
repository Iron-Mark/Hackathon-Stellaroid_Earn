# AGENTS.md

This file provides repository-specific guidance for coding agents working in this repository.

## What this repo is

This is the **Stellar PH Bootcamp** bootcamp repository — a participant-facing guide, not a production codebase. It packages:

1. **`README.md`** — 5-step walkthrough: install toolchain → complete assigned Soroban contract → `cargo test` (≥3 tests) → deploy to Stellar **testnet** → submit on Rise In.
2. **`docs/reference/pre-workshop-setup-guide.pdf`** — participant install guide (Rust, Stellar CLI, WASM target, Freighter).
3. **`docs/reference/freighter-integration.md`** — generalized Next.js + Soroban + Freighter integration recipe.
4. **`frontend/`** - Next.js `16.5.3` (App Router, Node `26.x`) + React `19.3.1` + Framer Motion `15.0.3` dApp using `@stellar/stellar-sdk` and `@stellar/freighter-api`. Composition: `app/` (layout, page, `/about`, `/app`, `/issuer`, `/issuer/register`, `/issuer/batch`, `/proof`, `/proof/[hash]`, `/proof/[hash]/embed`), `components/` (`about/`, `actions/`, `activity/`, `app/`, `demo/`, `issuer/`, `landing/`, `layout/`, `milestones/`, `onboarding/`, `proof/`, `ui/`, `wallet/`, plus Ask AI footer row from `#249`), `hooks/`, `lib/` (config, contract-client, contract-read-server, demo-data, errors, events, format, freighter, i18n, issuer-registry, motion, proof-metadata, types, utils, with-timeout, batch-issuance), `styles/globals.css` (Tailwind v4 `@theme` design tokens). Security: HTTP security headers + CSP in `next.config.ts`; dynamic proof routes cached with `revalidate=60` and guarded with a hex-format check before any RPC call.
5. **`docs/archive/bootcamp-setup-2026-04/setup-todo.md`** — archived local setup progress tracker (A–E sections: Environment, Manual pre-workshop, Contract deploy, Rise In, Phase 2 fullstack).
6. **`docs/archive/bootcamp-setup-2026-04/fullstack-prompt-template.md`** — archived v3 prompt template for generating a Stellar dApp idea + Soroban contract files + frontend design brief. Used in Phase 2 after the Contract ID is deployed. Refined against the `stellar-dev`, `ui-ux-pro-max`, and `superpowers/writing-skills` plugins.

The assigned Soroban contract itself is **not** in this repo — participants clone a separate facilitator-provided contract repo.

## Common commands

### Frontend (`frontend/`)
```bash
npm install
npm run dev       # next dev
npm run build     # next build
npm run start     # next start (after build)
npm run lint      # next lint
```

### Stellar CLI (environment setup)
Do not assume the local shell has Rust, Cargo, Stellar CLI, or a funded key on PATH. Verify the active runtime first.

Known project baseline from the original codespace was Rust 1.95, `wasm32v1-none` + `wasm32-unknown-unknown` targets, Stellar CLI 27.0.0 at `~/.local/bin/stellar`, and a funded testnet key aliased `my-key`, but local Windows checkouts may differ.

```bash
export PATH="$PATH:$HOME/.local/bin"   # if stellar is not on PATH
stellar --version
stellar keys address my-key
```

### Contract workflow (once a contract is cloned into this workspace)
```bash
cargo test
cargo build --target wasm32-unknown-unknown --release
stellar contract deploy \
  --wasm target/wasm32-unknown-unknown/release/<crate>.wasm \
  --source my-key \
  --network testnet
```

## Stellar CLI v26+ gotchas

- `--global` flag is **removed** from `stellar keys generate` — global is the default. Use `--fund` to auto-fund at creation: `stellar keys generate my-key --network testnet --fund`.
- Prefer the **prebuilt binary** from GitHub releases over `cargo install --locked stellar-cli` in constrained environments (the from-source build pulls hundreds of crates and can OOM in small containers).

## Frontend architecture (at a glance)

The integration follows the flow documented in `docs/reference/freighter-integration.md`:

- **Config layer** reads `NEXT_PUBLIC_*` env vars (RPC URL, network passphrase, contract ID, read address). Network passphrase **must** match the network the contract is deployed on.
- **Wallet layer** (`lib/` + `hooks/`) wraps `@stellar/freighter-api` — connection state, public key, network check, sign.
- **Contract client** (`lib/`) builds transactions with `@stellar/stellar-sdk`: read-only calls via `simulateTransaction` using the read address; writes sign via Freighter and submit via Soroban RPC. Handles ScVal arg serialization, return-value decoding, and error normalization.
- **UI components** are marked `"use client"` because Freighter is a browser-only API.
- **Security** (`next.config.ts`): CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and HSTS on every route. `/proof/[hash]` pages validate the hash format before any RPC call and use `revalidate=60` for CDN caching. `robots.ts` keeps `/proof/[hash]/embed`, `/talent/*`, `/opportunity/*`, and `/api/` out of search; proof detail pages stay crawlable on purpose, for portfolio sharing.
- **MCP surface** (`frontend/src/app/api/[transport]/route.ts`): Read-only public MCP endpoint at `/api/mcp` with per-IP rate limiting, batch caps, and a fast `HEAD /api/mcp` handler returning `204` (`Allow: GET, POST, DELETE, HEAD`, `Cache-Control: no-store`), verified live on `https://stellaroid.tech/api/mcp`.
- **Runtime, dependency, and CI posture (refreshed 2026-12-21):**
  - `frontend/` targets Node `26.x`, Next.js `16.5.3`, React `19.3.1`, and Framer Motion `15.0.3` (`#253`–`#255`, `#264`, `#266`–`#267`); `0` open Dependabot alerts and `0` npm audit vulnerabilities (`#250`–`#252`, `#260`).
  - Maintenance policy and smoke runbook live in `MAINTENANCE.md` (`#262`): version-scoped Dependabot holds (`soroban-sdk >= 28.0.0`, `@lobstrco/signer-extension-api >= 3.0.0`), `react-paired` grouping, and committed `scripts/templates/v0-archive-showcase/package-lock.json` (`#265`).
  - Protected `main` branch required check is `identity-guard`; `frontend-ci.yml` is path-filtered to `frontend/**`.

When editing the frontend, treat the integration guide as the canonical spec.

## What not to do

- Don't commit `vs_buildtools.exe`, `install.cmd`, or other Windows-only artifacts — this repo is consumed cross-platform and those belong in the PDF guide, not the tree.
- Don't add a backend unless a participant's submission needs one (`backend/` is explicitly optional per the README's repo structure).
- Don't deploy to mainnet from examples — all flows target **testnet**.
- Don't add `Co-Authored-By: Codex` (or any Codex co-author trailer) to commits, PRs, or other `gh` actions. Commits and PRs should be authored solely by the user.
- Don't use the deprecated `soroban contract ...` CLI in examples or docs — use `stellar contract ...` (Stellar CLI v21+).

## Standing decisions

Settled calls with reasons, so they are not re-litigated. Each was decided once and costs real time to reopen.

- **The 62 testnet wallet accounts are 30 independent participants plus 32 QA accounts I operate.** State that split beside the figure every time it appears, never the bare 62. A prior snapshot was 54 (30 independent plus 24 QA). The combined count is my decision and is not open for debate; what is required is that the split travels with it.
- **Write in first person singular.** This is a one-person build, so submission, pitch, and case-study copy says "I", never "we".
- **Copy rules:** no em dashes anywhere, "graduate" rather than "student", and every money reference qualified as Stellar testnet with no monetary value.
- **Never modify seeded demo exhibit #1.** A live demo surface reads it. Exhibit #0 is the released example; #1 must stay funded.
- **Path-based i18n and hreflang routing were evaluated and rejected on 2026-07-20** as net-negative for a testnet demo. Do not re-propose international SEO.
- **`/start` is intentionally English-only,** along with outreach copy pointing at it. Do not localize one without the other.
- **Community Stellar MCP repositories are not official.** Only first-party dependencies belong in the MCP server.

See [`HANDOFF.md`](HANDOFF.md) and [`MAINTENANCE.md`](MAINTENANCE.md) for repository state, branch invariants, smoke checks, and the traps that have already cost a debugging cycle.

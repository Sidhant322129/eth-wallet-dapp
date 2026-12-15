# Post-Deployment Security Maintenance Report — `eth-wallet-dapp`

## 1. Incident & Root Cause Analysis
GitHub Actions **Security Scanning #29** ([47968629637](https://github.com/Sidhant322129/eth-wallet-dapp/actions/runs/47968629637)) passed Gitleaks but failed all three `npm audit` jobs due to newly published advisories:

1. **Primary Production Vulnerability (`ws`, High — `GHSA-37g9-w4hg-h9qr` / `CVE-2026-140009`)**:
   - Affected versions: `ws` `8.0.0 - 8.22.2` (Memory exhaustion DoS via unbounded automatic pong responses); patched in `8.23.0+` (`8.23.1` latest).
   - **Frontend**: `ethers@6.17.0` → `ws@8.21.0` (`2` high production vulnerabilities).
   - **Backend**: `ethers@6.17.0` → nested `node_modules/ethers/node_modules/ws@8.21.0` (`2` high production vulnerabilities), even though top-level `ws` was `^8.23.0`.
   - **Contracts**: `ethers@6.17.0` → `ws@8.21.0` and `viem@2.58.7` → `ws@8.21.0` (`hardhat@2.30.0` uses `ws@7.5.14`, unaffected by this 8.x advisory).
   - `npm audit fix --force` recommended downgrading `ethers` to `5.8.0` (breaking change), which was rejected to preserve Ethers.js v6.

2. **Additional New Development-Only Advisories**:
   - **Frontend**: `cross-spawn` (`7.0.0 - 7.1.0`, **Critical**, Windows batch command injection) and `minimatch` (`11.0.6 - 11.0.9`, **High**) — both fixable via non-breaking `npm audit fix`.
   - **Contracts**: `cross-spawn` (**Critical**, dev-only) — fixable via non-breaking `npm audit fix`.

## 2. Safe Dependency Remediation & Overrides
- **Ethers.js v6 Preserved**: All three subprojects remain on `ethers@6.17.0`.
- **Scoped `overrides` Applied**:
  - `frontend/package.json`: `"overrides": { "ethers": { "ws": "^8.23.0" } }` → resolved `ws@8.23.1`.
  - `backend/package.json`: `"overrides": { "ethers": { "ws": "$ws" } }` + removed stale nested `node_modules/ethers/node_modules/ws` lockfile entry → resolved `ws@8.23.1 deduped`.
  - `contracts-project/package.json`: `"overrides": { "ethers": { "ws": "^8.23.0" }, "viem": { "ws": "^8.23.0" } }` → resolved `ws@8.23.1` while preserving `hardhat@2.30.0`'s `ws@7.5.14`.
- **Non-Breaking `npm audit fix`** (no `--force`): Patched `cross-spawn` and `minimatch` (`11.x`) in `frontend` and `cross-spawn` in `contracts-project`.

## 3. Before & After Audit Results
| Component | Before (Prod `--omit=dev`) | After (Prod `--omit=dev`) | Before (Full) | After (Full) |
|---|---|---|---|---|
| **Frontend** | `2` high | **`0` vulnerabilities** | `6` (`1` low, `1` mod, `3` high, `1` crit) | `2` (`1` mod, `1` high — dev-only `esbuild`/`vite`) |
| **Backend** | `2` high | **`0` vulnerabilities** | `4` (`2` mod, `2` high) | `2` (`2` mod — dev-only `minimatch`/`nodemon`) |
| **Contracts** | `0` | **`0` vulnerabilities** | `45` (`17` low, `14` mod, `13` high, `1` crit) | `41` (`19` low, `15` mod, `7` high, `0` crit — Hardhat 2 dev baseline) |

## 4. Regression Test & Production Verification Results (Commit `dac86bf`)
- **Backend (`cd backend && npm test`)**: `20/20` passed (`4` suites, `9.70s`).
- **Frontend**: `npm run lint` (`0` errors), `npm test` (`7/7`, `138.09ms`), `npm run build` (`188` modules, `1.68s`), `npm run test:browser` (`3/3` Playwright suites).
- **Smart Contracts (`cd contracts-project && npx hardhat test`)**: `8/8` passed (`944ms`).
- **DevOps Gate & Uptime Tests**: `10/10` passed (`156.34ms`).
- **GitHub Actions (`dac86bf`)**:
  - **CI** ([47970921079](https://github.com/Sidhant322129/eth-wallet-dapp/actions/runs/47970921079)): `Frontend CI` (`15s`), `Backend CI` (`19s`), `Smart Contract CI` (`20s`) — **PASS**.
  - **Security Scanning** ([47970921236](https://github.com/Sidhant322129/eth-wallet-dapp/actions/runs/47970921236)): `Gitleaks` (`7s`), `Frontend` (`13s`), `Backend` (`11s`), `Contracts` (`20s`) — **PASS**.
  - **CodeQL** ([47970921258](https://github.com/Sidhant322129/eth-wallet-dapp/actions/runs/47970921258)): **PASS**.
  - **CD** ([47971069703](https://github.com/Sidhant322129/eth-wallet-dapp/actions/runs/47971069703)): `Verify Gates` (`14s`), `Deploy Render` (`52s`), `Deploy Vercel` (`35s`), `Production Smoke Tests` (`17s`), `Playwright Browser Tests` (`33s`) — **PASS**.
- **Live Production Smoke (`scripts/smokeTestProduction.mjs`)**: `22/22` passed.
- **Live Uptime Probe (`scripts/uptimeCheck.mjs`)**: Frontend `200` (`615ms`), `/health` `200` (`185ms`), `/health/ready` `200` (`214ms`, `database:"up"`, `blockchainRpc:"up"`).

## 5. Dependabot PR Status
- **PR #10 (`/backend` minor/patch)** & **PR #11 (`/frontend` minor/patch)**: Previously failed all 3 audit jobs due to `ws@8.21.0`; superseded by `dac86bf` (Dependabot automatically queued rebases `47971093854` and `47971093779`). Neither was merged with failing checks.
- **PR #7 & PR #8 (`actions/checkout` `6→7`, `actions/setup-node` `6→7`)**: Open GitHub Actions updates (optional).

## 6. Remaining Limitations
- Dev-only advisories remain in `vite <=6.4.3` (`frontend`), `nodemon` (`backend`), and Hardhat 2.30.0 tooling (`contracts-project`) because remediation requires breaking major upgrades (`vite@8`, `hardhat@3`). None affect production runtime bundles or API servers.
- `gh` CLI is not installed on the local Windows workstation; workflow metadata and job durations were retrieved from GitHub Actions web pages, and internal Render/Vercel deployment IDs remain stored in GitHub Actions job summaries.

## 7. December 15, 2026 Maintenance Cycle (Commit `72caef1`)
- **Merged Dependabot PRs**:
  - **PR #7** (`actions/checkout` `v6` → `v7`, `d76b80d`): Merged.
  - **PR #8** (`actions/setup-node` `v6` → `v7`, `198d553`): Merged.
  - **PR #11** (`frontend` dependency updates, `fd78bfd`): Merged.
  - **PR #13** (`backend` dependency updates, `72caef1`): Merged.
- **Verified Runtime Commit**: `72caef1` (`Merge pull request #13 from Sidhant322129/dependabot/npm_and_yarn/backend/backend-minor-and-patch-f1bd8b26ce`).
- **GitHub Actions Results (`72caef1`)**:
  - **CI #37** ([49500563596](https://github.com/Sidhant322129/eth-wallet-dapp/actions/runs/49500563596)): **Passed** (`Frontend CI` `12s`, `Backend CI` `26s`, `Smart Contract CI` `21s`).
  - **CodeQL #39** ([49500563615](https://github.com/Sidhant322129/eth-wallet-dapp/actions/runs/49500563615)): **Passed**.
  - **Security Scanning #40** ([49500563721](https://github.com/Sidhant322129/eth-wallet-dapp/actions/runs/49500563721)): **Passed** (`Secret Scan (Gitleaks)` `5s`, `Dependency Audit (Frontend)` `12s`, `Dependency Audit (Backend)` `9s`, `Dependency Audit (Contracts)` `15s`).
  - **CD #52** ([49500772615](https://github.com/Sidhant322129/eth-wallet-dapp/actions/runs/49500772615)): **Passed** (`2m 29s` total — `Verify Required Gates & Commit Tip` `8s`, `Deploy Backend (Render)` `37s`, `Deploy Frontend (Vercel)` `32s`, `Production Smoke Tests` `17s`, `Mocked Wallet Browser Tests (Playwright)` `44s`).
  - **Uptime Monitoring #28** ([49501476344](https://github.com/Sidhant322129/eth-wallet-dapp/actions/runs/49501476344)): **Passed** (`10s` total; `Check Production Availability` `7s`).
- **Live Uptime Endpoint Probe (`scripts/uptimeCheck.mjs`)**:
  - Frontend (`https://eth-wallet-dapp-eta.vercel.app`): **UP (`200`)**, `778ms`
  - Backend `/health`: **UP (`200`)**, `403ms`
  - Backend `/health/ready`: **UP (`200`)**, `1172ms` (`{"database":"up","blockchainRpc":"up"}`)
- **Git Synchronization**: Local `main` synchronized with `origin/main`, working tree clean.

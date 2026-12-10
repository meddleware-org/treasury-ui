# Security Audit — `treasury-ui`

**Classification:** Internal security review
**Project:** `repos/treasury-ui` — `@meddleware/treasury-ui`, Vue 3 organisation treasury console (overview, accounts, activity; standalone SPA + `TreasuryView` library, embedded in the dashboard)
**Project type:** Vue app + UI library
**Template:** AUDIT_TEMPLATE.md (2026-11-01) + AUDIT_TEMPLATE_SUI_CLIENT.md (2026-10-08) + AUDIT_TEMPLATE_TS.md (2026-11-01) + AUDIT_TEMPLATE_VUE.md (2026-11-01) + AUDIT_TEMPLATE_IMG.md (2026-10-08) + AUDIT_TEMPLATE_A11Y.md (2026-11-01)
**Sui SDK:** `@mysten/sui ^2.36.0` (installed 2.36.0, one copy; `npm ls` single version)   **Transport:** gRPC through wallet-adapter; optional read-indexer over HTTPS
**Networks:** testnet (recorded deployment); any other network says "The treasury is not available on <network>. Switch to testnet." (0.0.27; the networks offered come from the deployment records) instead of querying
**On-chain packages consumed:** `access_gate` (reads only) through `@meddleware/access-gate-client/deployments` (0.0.9: testnet `0xd7ddaa94…88c9`, PlatformConfig `0x3f81489d…e7b5`; reads use `originalId`)
**Package manager / lockfile:** npm 11, committed (also copied into the image for SBOM tools)   **Module format / publish model:** ESM; ships source (library) + SPA image
**Runtime targets:** browser   **Peer dependencies:** `@meddleware/wallet-adapter >=0.0.22 <0.2.0` (0.0.27; was `>=0.0.12`)
**Build tool:** vite 8.3, `@vitejs/plugin-vue` 6.0.9, vue 3.5.43, vue-tsc 3.3.x, TypeScript 6.0.3, vitest 5.0.3
**Hosting:** container image on static-server (CSP and HSTS from the server); no static-host `_headers` file
**Embedding hosts:** the dashboard (`TreasuryView`, own scoped `qt.css`, no shell chrome; dashboard requires `^0.0.16`)
**VITE_\* inventory:** `VITE_NETWORK` (testnet|mainnet, baked, selects the network only), `VITE_INDEXER_URL` (optional read-indexer base URL, baked, display data), `VITE_DOCS_URL` / `VITE_DEV_URL` (footer links, baked); all public, none selects an on-chain id; all four are in `.env.example`
**Images:** `quay.io/meddleware-org/treasury-ui:0.0.18@sha256:d9a2f3aa27cb041d8fd69558a7cbd904331b58b15e2c4f9ecf42a17621c88b21` (Docker Hub mirror, same digest; cosign keyless signature verified 2026-10-18 against the workflow-anchored identity, `verify-digests.sh` 16/16; SPDX SBOM attestation, build provenance). Superseded 0.0.17 was `sha256:8e155ce3…b259`
**Base images:** build `node:24-slim@sha256:0e0ff40c…f9b6`; runtime `quay.io/meddleware-org/static-server:0.1.8@sha256:e32cf42b…4000` (0.0.18 is built on 0.1.8; the 0.0.17 image deployed 2026-10-09 carried 0.1.7)
**Runtime user:** `USER 65534:65534`   **Runtime FS:** read-only root, no writable mounts
**Deployed by:** `post-bootstrap/treasury-ui/overlays/default`; digest from `config/images.yaml`
**Build args:** `VITE_NETWORK`, `VITE_INDEXER_URL` and `CSP` — none secret, none a test switch
**Deployment status:** *(Latest, 2026-11-06 follow-up wave: `0.0.26` is released (CI green, signed) and deployed; pinned `sha256:7ad9506b…47d7` by consensus, the running pods' image digest equals it. It adds the end-to-end build mode that lets the sweep cover the console with data (F19 resolved). It takes `@meddleware/ui` 0.1.39 where the app uses it and the Dependabot merges of 2026-11-06 (image bases, dev tools).)* *(Current, 2026-11-05: `0.0.25` is released (npm and image, CI green, signed) and deployed; `config/images.yaml` pins `sha256:3d156a93…094e` by consensus (quay.io and Docker Hub agree, cosign valid) and the running pod's image digest equals it; the public host answers 200 and the rendered footer links to `https://meddleware.co.uk/legal/`. The text below is the earlier history, kept as written.)* npm v0.0.18 (2026-10-18); image `quay.io/meddleware-org/treasury-ui` serving `treasury.meddleware.co.uk` at 0.0.18 (`sha256:d9a2f3aa…8b21`; release tag `v0.0.18` = `5f07179`; released, signature verified and deployed 2026-10-18, rollout succeeded; 0.0.17 `sha256:8e155ce3…` was deployed 2026-10-09; live headers re-checked 2026-10-18; live bundle carries only `access_gate` `0xd7ddaa94…` and PlatformConfig `0x3f81489d…`, none of the superseded ids, checked 2026-10-18); embedded in dashboard 0.1.85
**Review date:** 2026-10-03 (first pass) · re-verified 2026-10-09 · fix wave 2026-10-18 (0.0.18, released and deployed); 0.0.22 released 2026-10-30 (Point the developer-docs and indexer links at the machine zone (ADR-0005); current @meddleware packages); 0.0.23 released 2026-10-30 (Dependency updates (minor and patch groups) and workflow action bumps); 0.0.24 released 2026-10-31 (Shared chain context, ui components and accessibility gates); frontend-wave delta review 2026-11-01 (real review of the 2026-10-19 → 2026-11-01 changes; see the delta section) · 2026-11-07 (mainnet-readiness sweep) · 2026-11-08 (brand mark)
**Reviewer:** Internal review
**Severity ceiling:** Low — read-only; nothing is signed and no wallet is needed.
**Status:** Part B documentation pass 2026-11-26 (F22 RESOLVED, unreleased); re-verified 2026-10-09; fix wave 2026-10-18 (0.0.18; released and deployed 2026-10-18, signature verified, rollout succeeded)

---

## Executive summary

The organisation's accounting view: the platform's `PlatformConfig` (treasury address, commission),
the treasury's SUI, the gates the treasury administers, and recent mints and consumes. It shares
dao-ui's foundation without the governance surface. Every object and event read goes through
access-gate-client; the app formats and renders. The B3 work (reads through the domain client,
network from wallet-adapter, `.env.example`) is already in place.

This first pass found and fixed, in 0.0.10:

- **F3 (Low)** — the treasury balance counted only coin objects, leaving out SUI held in the
  treasury's address balance (SIP-58).
- **F4 (Low)** — the treasury and epoch reads had no stale-result guard across network switches.
- **F5 (Info)** — `SECURITY.md` described dao-ui's export and composables.

Re-verified 2026-10-09 (0.0.17; 12 unit tests then, 27 in 0.0.18, type-check and all three linters green, audit gate
1 allowlisted / 0 open; live site `treasury.meddleware.co.uk` read the same day). F1 to F6 hold. Since
the first pass:

- **F7 (Low, RESOLVED 0.0.13)** — the treasury address is shown in full.
- **F9 (Low, RESOLVED 0.0.16–0.0.17)** — the image release runs the full CI workflow, scans the
  published image before cosign signs it, ships the lockfile for SBOM tools, serves
  `/THIRD_PARTY_LICENSES`, runs as an explicit `USER 65534:65534` on static-server 0.1.7, and the pod
  sets `automountServiceAccountToken: false`.
- The newly applicable lens checks found three defects, all fixed in 0.0.18 (commit `518e0d1`): **F10 (Low,
  RESOLVED)** the unit tests run in `node-ci.yml` and so in both release gates; **F11 (Info, RESOLVED)**
  the unused `.dao-notice` rule that drew `--warning` as text is removed and a test pins it; **F12 (Info,
  RESOLVED)** the 0BSD `LICENSE` file is added.
- Accepted or maintainer items: **F13** blanket `connect-src https:` (ACCEPTED-RISK); **F15** the cosign identity pinned the repository, not the
  workflow (RESOLVED 2026-10-18: the workspace `verify-digests.sh` default is now workflow-anchored); **F14**, the npm
  job's gate being a subset of CI, is RESOLVED in 0.0.18,
  **F16** registry mirror and credential inventory (DEFERRED, maintainer); **F8** records that the
  balance and epoch reads are made directly through the core client (ADJUDICATED).

The severity ceiling stays Low.

**2026-11-01 update.** Between 0.0.21 and 0.0.24 the console was rebuilt on the shared components and a shared chain context. The review found a real defect in that context — a network change during the first load left the new network without data (F17, fixed in 0.0.25 with tests) — corrected a misleading CI comment (F18) and recorded that the sweep saw only the empty and error states because the console had no stub chain (F19; **resolved 2026-11-06 in 0.0.26** by an end-to-end build mode with a stub chain, after which the sweep covers the tabs with data — 545 tests on five browsers).

## Threat model / trust boundaries

| Actor | Holds / proves | Can do | Bounded by |
| --- | --- | --- | --- |
| Viewer | nothing | read | no signing path (I1) |
| Anyone on-chain | gate names, event fields | publish crafted strings | text interpolation; links through `ExplorerLink` (`safeHref`) |
| Full node / indexer | objects, events, balances | lie, omit, go down | display only; exact types; indexer display-only with full-node fallback (https only, size-bounded, redirects refused, timeout — in access-gate-client) |
| Static host / CDN | headers and served bytes | modify or strip them | digest-pinned image, CSP and HSTS from static-server (B.VUE-1) |
| Whoever controls the build environment | `VITE_NETWORK`, `VITE_INDEXER_URL` | point the console at another network or indexer | public values; no id or test switch; the indexer is display data (I1, F13) |
| Embedding host (dashboard) | the page around `TreasuryView`, the shared wallet | switch network under the view | network watcher resets every composable (I4); the view injects its own scoped CSS only |
| Base-image publisher, registry, CI publish job | image layers, what is signed | ship altered bytes | digest pinning, Trivy before cosign, keyless signature, SBOM and provenance (B.2, F9) |

### On-chain dependency matrix

| Object / package | ID (original-id · published-at) | Sourced from | Used as | If stale, wrong or attacker-supplied | Fails open / closed |
| --- | --- | --- | --- | --- | --- |
| `access_gate` package, testnet | `0xd7ddaa94…88c9` · same (fresh publication 2026-10-09) | `deployments` export of access-gate-client 0.0.8 | type and event filter (`originalId`) only; no call target | a look-alike package's events or objects displayed | closed: exact types; `accessGateDeployment` throws and each composable reports it |
| `PlatformConfig`, testnet | `0x3f81489d…e7b5` | same | read for the treasury address and commission | wrong treasury address shown, wrong balance read | closed on a read failure (error shown); display only |
| `AdminCap`, `Gate`, `AccessMinted`, `AccessConsumed` | defined at `originalId` | derived inside access-gate-client | owned-object and event reads | look-alike objects or events listed | closed (exact types, strict decoding in the client) |
| mainnet, localnet | none recorded | — | — | — | closed (error, no query) |

## Severity scale

Critical / High / Medium / Low / Info / Positive.

## Scope

- **In scope (0.0.17):** `src/**` (`config.ts`, `wallet.ts`, `TreasuryView.vue`, `App.vue`,
  composables, tabs, `AmountCell.vue`, `styles/qt.css`), `index.html`, `Dockerfile`, workflows,
  `.github/audit-gate.mjs`, `.github/dependabot.yml`, `scripts/third-party-licenses.mjs`, `SECURITY.md`,
  `.env.example`; the manifests in `post-bootstrap/treasury-ui/` (read-only).
- **Out of scope:** access-gate-client, wallet-adapter, ui (own audits).
- **Environment (2026-10-09):** `npm test` 12/12 (2 files, vitest 5.0.3); `vue-tsc`; stylelint, eslint,
  html-validate; production build; audit gate (1 allowlisted advisory, 0 open); `npm pack --dry-run`;
  live headers and bundle of `treasury.meddleware.co.uk`. `CHANGELOG.md` exists from 0.0.18; earlier
  releases are in `git log` only. 2026-10-18: `npm test` 27/27 (3 files), all linters, build, licence check
  and the audit gate pass on 0.0.18.

## Findings

### F1 — Read-only, no XSS sinks

**Severity:** Positive — no transaction is built or signed and no component uses the wallet (the
shim exists for future signing); no `v-html`; chain strings render as text; every link is
`suiExplorerUrl(…)` through `ExplorerLink`'s `safeHref`. Re-checked 2026-10-09 (`grep` over `src/`): no
`v-html`, `innerHTML`, `eval` or `fetch`; `useWallet` is defined in `src/wallet.ts` and called by no
component.

### F2 — Ids and network from the shared sources

**Severity:** Positive — the network is wallet-adapter's shared selector (the standalone build sets
`VITE_NETWORK` once); ids come from the recorded deployment; with none, every access_gate composable
reports it instead of querying. `VITE_*` values are public (network, indexer, docs links).
Re-verified 2026-10-09: the live bundle carries exactly `access_gate` `0xd7ddaa94…88c9` and PlatformConfig
`0x3f81489d…e7b5` (the republished package; no superseded id).

### F3 — Treasury balance left out the address balance

**Severity:** Low   **Disposition:** RESOLVED (0.0.10)
**Where:** `src/composables/useTreasury.ts`
**Issue / impact:** the balance came from `coinBalance` (coin objects only); SUI sent to the treasury
with `send_funds` sits in its address balance and was not shown, so the accounting view
under-reported holdings.
**Remediation / evidence:** reads `balance.balance` (coins plus address balance, per the gRPC
`Balance` definition). Test "counts coin objects and the address balance". Same fix as dao-ui F7.
Commit `bf2e970`; re-read 2026-10-09: `useTreasury.ts` unchanged.

### F4 — Stale treasury and epoch reads

**Severity:** Low   **Disposition:** RESOLVED (0.0.10)
**Where:** `src/composables/useTreasury.ts`, `src/composables/useEpoch.ts`
**Issue / impact:** no generation guard: an older read resolving last overwrote the newer network's
value, and a failed read left the previous address's balance displayed.
**Remediation / evidence:** `latest()` guards both; the balance clears on an unknown address and on
failure. Tests for ordering and clearing ("keeps the newest address when an older read resolves last",
"clears while the address is unknown, and on a failed read"). Every composable also resets on a network
change (`onChainContext`). Commit `bf2e970`; re-read 2026-10-09.

### F5 — `SECURITY.md` described dao-ui

**Severity:** Info   **Disposition:** RESOLVED (0.0.10) — the scope now names `TreasuryView` and this
app's composables, and drops proposals.

### F6 — Supply chain and local env files

**Severity:** Low   **Disposition:** RESOLVED (0.0.10) — `npm ci` everywhere; the audit gate (TS lens
B.TS-3) in CI (`node-ci.yml`, which the image release now calls, F9) and the npm publish workflow;
`.env*` ignored except `.env.example`. Re-run 2026-10-09: `audit-gate.mjs` reports 1 high/critical
advisory (GHSA-vfj7-8cjw-p6xm, allowlisted to 2027-01-01, dev tooling only), 0 not allowlisted.

### F7 — Treasury addresses were truncated

**Severity:** Low   **Disposition:** RESOLVED (0.0.13, `d52e819`)
**Where:** `src/tabs/OverviewTab.vue`, `src/tabs/AccountsTab.vue`
**Issue:** the treasury address (where the platform commission lands) was shown truncated.
**Impact:** a truncated address is the form address-poisoning look-alikes imitate; the console is the
place an operator would check the commission recipient.
**Remediation / evidence:** both tabs render the treasury address in full (`:truncate="false"` on
`CopyableAddress` and `ExplorerLink`) with a copy control and an explorer link through `safeHref`. Event
actors in the Activity tab and gate object ids stay truncated with the full value on the link; they
are log entries, not recipients.

### F8 — Balance and epoch are read directly through the core client

**Severity:** Info   **Disposition:** ADJUDICATED
**Where:** `src/composables/useTreasury.ts` (`core.getBalance`), `src/composables/useEpoch.ts` (`getCurrentSystemState`)
**Issue:** ADR-0001 keeps typed Move-object and event reads in the domain client. These two calls read
framework state (a SUI balance, the epoch), which no domain client owns.
**Impact:** none for layering in practice: they build no transaction, decode no Move object and use no
package id; the `suiBoundary` lint passes (lint clean 2026-10-09). The balance is a display figure
(F3), the epoch feeds the status bar only.
**Remediation / evidence:** decided: generic framework reads stay in the app; a failed epoch read is
non-fatal and commented as such (`useEpoch.ts`), the balance read clears and shows its error (F4).

### F9 — Image release gate, scan, notices and runtime user

**Severity:** Low   **Disposition:** RESOLVED (0.0.16 `7a451b9`, 0.0.17 `9df71b7`)
**Where:** `.github/workflows/docker-publish.yml`, `Dockerfile`, `scripts/third-party-licenses.mjs`, `post-bootstrap/treasury-ui/base/deployment.yaml`
**Issue:** the image release was gated by a subset of CI (audit, type-check, unit tests), the published
image was not scanned before signing, the lockfile was not in the image (the SBOM saw only the base), no
third-party licence texts were served with the bundled npm code, and the runtime user was only
inherited from the base.
**Impact:** a tag could ship what CI would have refused; an SBOM that misses the bundled dependencies;
redistributed MIT/Apache code without its notices.
**Remediation / evidence:** `verify` calls `node-ci.yml` (`workflow_call`) and every build job `needs`
it (with the unit tests since `fd41da4`, F10); the merge-and-sign job builds per architecture, merges the manifest,
runs Trivy on the merged digest (CRITICAL/HIGH, fixable only, `exit-code: 1`) before `cosign sign`, then
an SPDX SBOM attestation and build provenance for quay.io and Docker Hub, with no `continue-on-error`
on the public path; the Dockerfile runs `npm run licenses` in the build stage and copies
`package-lock.json` to `/usr/share/doc/treasury-ui/`; `/THIRD_PARTY_LICENSES` returns HTTP 200 on the
live site (2026-10-09) and CI runs `check:licenses`; the runtime base is static-server 0.1.7 (Go 1.26.9) at the 2026-10-09 review (0.1.8 in 0.0.18)
with an explicit `USER 65534:65534`; the pod sets `automountServiceAccountToken: false`, `runAsNonRoot`
uid 65534, read-only root, all capabilities dropped, `RuntimeDefault` seccomp, probes and limits; the
digest is identical in `config/images.yaml` and the overlay; all images cosign-verified 2026-10-09
and again 2026-10-18 (`verify-digests.sh`, 16/16 both times). Not run: a Trivy *config* scan of the Dockerfile and manifests (the image
scan runs at release).

### F10 — Unit tests are not run by CI or by the release gate

**Severity:** Low   **Disposition:** RESOLVED (0.0.18; commit `518e0d1` — `node-ci.yml` runs `npm test` since `fd41da4`, `npm-publish.yml` calls it)
**Where:** `.github/workflows/node-ci.yml` (no `npm test` step); `docker-publish.yml` `verify` calls it
**Issue:** CI runs the audit gate, type-check, the three linters, the build and the licence check, but not
the 12 unit tests (as audited 2026-10-09). Only the npm job's `verify` ran `npm test`. The image release's own `verify` job did
run `npm test` until 0.0.17 (`9df71b7`), which replaced it with a call to `node-ci.yml` (F9) and so
dropped the tests from the image gate; the comment in `docker-publish.yml` ("type-check, lint, tests,
build, licences") is wrong. TS lens: every test project that exists runs in CI.
**Impact:** a regression in the composables (stale-read guards, total balance, exact-type activity)
could merge and be released as an image without any gate failing; the npm job would still catch it for
the library.
**Remediation / evidence:** `node-ci.yml` has an `Unit tests` step (`npm test`, between the HTML lint and the
build) since `fd41da4`; both `docker-publish.yml` and, from 0.0.18, `npm-publish.yml` `verify` call that
workflow, so the image and the package are gated on the same checks. Verified by reading the workflows
2026-10-18; the suite runs 27/27 locally.

### F11 — `--warning` drawn as text in an unused rule

**Severity:** Info   **Disposition:** RESOLVED (0.0.18; commit `518e0d1` — rule deleted, pinned by `tests/design-tokens-used.test.ts`)
**Where:** `src/styles/qt.css:167-175` (`.dao-notice { border/color: var(--warning); background: color-mix(… var(--warning) 10% …) }`)
**Issue:** `--warning` is the bright yellow fill (2.0:1 on the light canvas). The rule draws it as text
(design-tokens audit F2, F10; dao-ui has the same rule). `grep` finds no use of `.dao-notice` in this
repo's `src/`, so the defect is latent: no shipped treasury screen shows it. The shared stylesheet is
exported with `TreasuryView`, so a host or a later screen using the class would inherit it.
**Impact:** none today; a future warning notice would be hard to read in the light theme (VUE lens
*Colour & links*, WCAG AA 4.5:1). design-tokens 0.1.9 (installed) provides `--warning-text`.
**Remediation / evidence:** the unused `.dao-notice` rule is removed from `qt.css`; `tests/design-tokens-used.test.ts`
fails if any `.vue` or `.css` file under `src/` sets `color: var(--warning)`, and also checks that every
custom property the app reads is defined by design-tokens (0.1.10). Browser contrast of this app's own screens is not checked per theme and season (the ui gallery axe gate
covers the shared components only).

### F12 — No `LICENSE` file although the package declares 0BSD

**Severity:** Info   **Disposition:** RESOLVED (0.0.18; commit `518e0d1` — `LICENSE` added)
**Where:** repository root; `package.json` (`"license": "0BSD"`); `npm pack --dry-run` 2026-10-09
**Issue:** the repository has no `LICENSE` file, so the published tarball carries only the SPDX id.
access-gate-ui, sealed-storage-ui, walrus-storage-ui and token-issuance-ui ship one. (dao-ui lacks it too.)
**Impact:** documentation and tooling only: licence scanners and consumers read the file; 0BSD asks for
no attribution, and the image serves the bundled dependencies' notices (F9).
**Remediation / evidence:** `LICENSE` holds the 0BSD text exactly as in access-gate-ui (copyright MeddleWare);
npm includes it in the tarball automatically (`npm pack --dry-run` 2026-10-18 lists `LICENSE` and
`CHANGELOG.md`).

### F13 — `connect-src` allows any https origin

**Severity:** Info   **Disposition:** ACCEPTED-RISK
**Where:** `Dockerfile` (`CSP` argument); live header read 2026-10-09
**Issue:** `connect-src 'self' https:` and `img-src 'self' data: blob: https:` are blanket allowances.
**Impact:** an injected script could send data to any https host. Script injection is the prerequisite,
and `script-src 'self' 'nonce-…'` with no inline script and no XSS sink (I3) is the control on that; the
console holds no key, no session and no private data (read-only).
**Remediation / evidence:** accepted: the full-node gRPC endpoint (wallet-adapter's per-network URL) and the
optional indexer (`VITE_INDEXER_URL`) are operator-configured per network, and enumerating them would
break white-label builds. Revisit when the hosts are fixed for mainnet.

### F14 — The npm publish gate is a subset of CI

**Severity:** Low   **Disposition:** RESOLVED (0.0.18; commit `518e0d1` — `npm-publish.yml` `verify` calls `node-ci.yml`)
**Where:** `.github/workflows/npm-publish.yml`
**Issue:** the npm job's `verify` runs `npm ci`, the audit gate, type-check and the unit tests, not the
full CI workflow (linters, licence check). The image release (F9) does run the full workflow on the
same tag.
**Impact:** a tag could publish the source package while the image job refuses the same commit. The
package is source only (`npm pack --dry-run` 2026-10-09: `src`, `index.html`, `vite.config.ts`,
`tsconfig.json`, README; no tests, fixtures or `.env*`).
**Remediation / evidence:** `verify` is now `uses: ./.github/workflows/node-ci.yml` (type-check, all three
linters, tests, build, licences, audit gate), as in the image release and access-gate-ui. The publish job
still builds, checks tag == version, publishes idempotently with provenance, and stays gated on the
`NPM_PUBLISH` variable. Verified by reading the workflow 2026-10-18.

### F15 — The cosign identity pins the repository, not the workflow

**Severity:** Info   **Disposition:** RESOLVED (2026-10-18, workspace `verify-digests.sh` default; was ACCEPTED-RISK)
**Where:** `bootstrap/images/verify-digests.sh` (workspace); this repository publishes no verify command
**Issue:** the cluster check accepted any workflow identity of `github.com/meddleware-org/treasury-ui`.
**Impact:** a workflow added by someone with write access could have signed an image the check would accept.
**Remediation / evidence:** fixed in the workspace script on 2026-10-18: the default identity in
`bootstrap/images/verify-digests.sh` is now `^https://github\.com/meddleware-org/${name}/\.github/workflows/docker-publish\.yml@refs/tags/v`
(`COSIGN_IDENTITY_REGEXP` still overrides it), so a signature from any other workflow or ref of the repository is
rejected. All 16 deployed and contingency images verified valid against it on 2026-10-18
(`STRICT=0 bash bootstrap/images/verify-digests.sh`, 0.0.18 included); 2026-10-09 (0.0.17) was
checked with the earlier repository-wide identity. This repository publishes no verify command, so the script
default was the only remaining problem.

### F16 — Self-hosted registry mirror and registry credentials

**Severity:** Info   **Disposition:** DEFERRED (FU-0009; maintainer; `OPERATOR_TASKS.md` "Image registry credentials — record scope and rotation")
**Where:** `docker-publish.yml` `mirror-private` job (`continue-on-error: true`); `QUAY_TOKEN`, `DOCKERHUB_TOKEN`
**Issue:** the `mirror-private` job (a digest-preserving copy of the published, signed image, not a rebuild) fails without registry credentials; the quay.io and Docker Hub
tokens are long-lived and not yet inventoried.
**Impact:** the mirror may lag; a leaked token could push an unsigned tag (the cluster pins digests and
verifies signatures, so it would not run).
**Remediation / evidence:** the mirror is listed as best-effort; the public jobs have no
`continue-on-error`. The credential inventory (scope, holder, expiry, rotation) is the maintainer item.

### Frontend wave delta review (2026-11-01) — 0.0.22 to 0.0.24 reviewed · 0.0.25 released and deployed 2026-11-05

Scope: the changes since the last substantive entry (2026-10-24, the runtime endpoint config): the console rebuilt from `@meddleware/ui` components (`UiDataTable`, `UiStatGrid`, the status bar), the shared chain context (`chainContext.ts`: one load per read, reset on a network change), `useTreasuryActivity` and `useGates` refactored on `@meddleware/web-utils` guards, the wallet binding on `createToolWallet`, the five-browser sweep and Lighthouse CI. The release tool's "re-verified" marks for these releases recorded no review; this section is the review. Read: `chainContext.ts`, `useTreasury.ts`, `useEpoch.ts`, `useGates.ts`, `useTreasuryActivity.ts`, `usePlatformConfig.ts`, the three tabs, `main.ts`, `vite.config.ts`, the workflows and the tests. Ran (with the locally packed `ui` 0.1.38, `design-tokens` 0.1.13, `web-utils` 0.0.2, `frontend-config` 0.0.2): the audit gate (0 not allowlisted; the two `extract-zip` advisories are allowlisted until 2027-01-31), `vue-tsc`, lint (stylelint, eslint, html-validate), `vitest` (4 files, 27 tests (23 before the fix below)), the production build, `npm pack --dry-run` (23 files, 37 KiB), and the browser suite on Chromium, Firefox, WebKit, a Pixel 7 and an iPhone 14 with the CI font (DejaVu Sans through fontconfig): **230 passed in 5.2 minutes**.

### F17 — After a network change during the first load, the new network never loaded
**Severity:** Medium   **Disposition:** RESOLVED
**Where:** `src/composables/chainContext.ts::shared` (used by `useEpoch`, `useGates`, `usePlatformConfig` and the activity read)
**Issue:** `shared` gives every component one load. A network change calls `reset()` (which clears the data and invalidates the guard of the load in progress) and then `load(true)`. But `load` returned the load already in flight before it looked at `force`, so the new network's call *joined the old network's load*: its answer was discarded by the generation guard, yet its `true` result marked the loader done. The new network then had no data (the status bar read "Epoch —", the tabs empty) and every later `load()` returned immediately because the loader was "done". Two new unit tests failed against the old code (the second run never started).
**Impact:** switching between testnet and mainnet quickly after opening the console left the new network blank until a manual reload, with no error shown. A read-only console, so no funds are at risk, but the page presented an empty treasury as the state of the chain.
**Remediation / evidence:** a load belongs to the epoch it began in: `reset()` starts a new epoch, a caller in a later epoch never joins an earlier load, and an earlier load never marks a later epoch done. `tests/chain-context.test.ts` (4 tests): one run for concurrent callers; a failure is not remembered as done; a network change while a load is in flight starts a new run; a late answer from the old network does not mark the new one done. 0.0.25.

### F18 — The CI comment said the browser tests use an end-to-end mode this console does not have
**Severity:** Info   **Disposition:** RESOLVED
**Where:** `.github/workflows/node-ci.yml`
**Issue:** the comment above the Lighthouse step said the browser tests rebuild the app "in e2e mode (a mock wallet and a stub chain)". Treasury-ui has no such mode (`src/` has no harness; `vite.config.ts` has no guard because there is nothing to guard); the tests build and serve the production app with every outside request refused.
**Impact:** a reader would believe a stub chain was under test, and that a test-only code path exists to be guarded.
**Remediation / evidence:** the comment states what runs. 0.0.25.

### F19 — The sweep covers the empty and error states only: no state with loaded data
**Severity:** Low   **Disposition:** RESOLVED (2026-11-06, 0.0.26)
**Where:** `e2e/a11y.spec.ts`, `e2e/open.ts`
**Issue:** every chain read goes through the gRPC client (`getBalance`, `getCurrentSystemState`, object and event reads), which cannot be faked at the fetch layer (gRPC-web is binary). The sweep therefore refuses all outside requests and checks the three tabs as a visitor first meets them — the reads failing, the page saying so. A table with rows (long addresses and event lists at 320 px and at 200% text) is not swept here; the shared components it uses are (`ui`'s gallery, F23 there).
**Impact:** a layout regression that appears only with data (a long address in a cell) would be caught by `ui`'s gallery or not at all; the wallet apps do not have this gap because their end-to-end build installs a stub chain.
**Remediation / evidence:** exact remediation: add an end-to-end build mode as the wallet apps have (`VITE_E2E=1 vite build --mode e2e`, `assertE2eOnlyInE2eMode`, an `e2e.ts` loaded behind the mode-and-flag condition, `check-prod-bundle` in CI and the Dockerfile) with `createStubClient` extended by the four reads the console makes, then sweep the tabs with rows. Not done in this pass because it adds a test harness to a read-only app and needs the stub client extended in `@meddleware/wallet-adapter/testing`; gate: before mainnet (Section D).
**Resolution 2026-11-06:** the end-to-end build mode was added exactly as the wallet apps have it, and it needed no change to `@meddleware/wallet-adapter`: `src/e2e.ts` (loaded by `main.ts` only when `MODE === 'e2e'` **and** `VITE_E2E === '1'`, both static) installs the shared mock wallet and a stub client that wraps `createStubClient` with the four reads this console makes (`getCurrentSystemState`, `core.getBalance`, `core.listEvents` with paging, plus the shared stub's `getObject`/`listOwnedObjects`). The gate reads are JSON (`include: { json: true }`), so the stub holds the platform config, three gates (one with a 90-character name, one paused, one frozen) and three AdminCaps in the client's own shapes; the events are BCS-encoded by hand (the event layouts are small, and `@mysten/sui` stays out of `src/` by the chain-access lint rule) — 26 alternating sales and uses so the Activity tab has two pages. `?chain=down` installs the mock wallet but leaves the real client, whose reads the test refuses: the existing error and empty states stay covered. `vite.config.ts` calls `assertE2eOnlyInE2eMode`; `check-prod-bundle` runs in CI and in the Dockerfile after the build; CI proves a production build with `VITE_E2E=1` fails and that the tarball holds no `e2e*` file (`!src/e2e*.ts` in `files`). `tests/e2e-data.test.ts` parses the stub's platform config, gates, admin caps and every event with the client's own parsers (the events through the strict re-encoding decode), so the stub cannot drift silently.

### F20 — Positive: the stale-read guards are tested (and, since 0.0.26, the harness that exists is guarded)
**Severity:** Positive
**Where:** `src/composables/*.ts`, `tests/composables.test.ts`
**Evidence:** (as of 0.0.25 a search of `src/` found no end-to-end code; since 0.0.26 `src/e2e.ts` exists and is guarded as F19 describes: mode-and-flag gate, `assertE2eOnlyInE2eMode`, the shared production-bundle scan in CI and the image build, the `VITE_E2E=1` refusal, the tarball check); `useTreasury` and `useEpoch` begin a `createGeneration` per read and apply a result only if it is still current (`composables.test.ts`, 23 tests with the real client parsing objects and decoding events); the published tarball is 23 files (`src/` only: no tests, no e2e).

### F21 — Positive: the shared sweep covers every screen and passes on five browsers with the CI font
**Severity:** Positive
**Where:** e2e/a11y.spec.ts (`defineA11ySuite`, AAA `gate`)
**Evidence:** three tabs (Overview, Accounts, Activity) in their offline empty and error states — each at AA and AAA (gating) in all ten theme × season looks, at 320 px, 200% text, in forced colours, under reduced motion and by keyboard — on five browser projects: 230 tests passed with the CI font in 0.0.25. **Since 0.0.26** the sweep covers seven states — the three tabs with data from the stub chain, the Activity tab's second page, and the three tabs with the node unreachable — and 545 tests pass on the five projects with the CI font (2026-11-06); no loaded-data defect was found.

### F22 — Drift: no `CONTRIBUTING.md`, most declarations, workflows and files undocumented
**Severity:** Low   **Disposition:** RESOLVED (2026-11-26, unreleased)
**Where:** the repository had no `CONTRIBUTING.md`, and most files (the configurations, the workflows, the scripts, the components' templates and styles, the tests and the e2e helpers) had no header or line-level comments.
**Remediation / evidence:** `CONTRIBUTING.md` is written; every file carries a header and line-level comments and every declaration a doc comment (`node scripts/check-docs.mjs --report treasury-ui` in the workspace: all 57 measured files meet the standard). The files synced from `@meddleware/frontend-config` (dependabot, postcss, stylelint, the allow-list) were refreshed from its commented templates with `npx mw-sync --write`; they match the published package only after that package's next release (Phase 5). The built bundle is unchanged: every built file is identical to the previous commit's once the scoped-style and chunk hashes are normalised.

### Delta notes (A11Y lens, `AUDIT_TEMPLATE_A11Y.md`)
- **Support promise:** the shared browserslist (`@meddleware/frontend-config/browserslist-config`); build target through `viteTarget()`; compat lints on.
- **Accessibility gates:** the shared sweep over three tabs (axe AA and AAA `gate`; 320 px reflow; 200% text; forced colours; reduced motion; keyboard incl. focus not obscured), Lighthouse CI on the production build, five browser projects in CI.
- **Known exceptions:** none disabled; the loaded-data states are swept since 0.0.26 (F19); the 44 px enhanced target size, link purpose and screen-reader announcements are reviewed from screenshots, not automated.
- **Supply chain:** `.github/audit-gate.mjs` with two dated `extract-zip` allowlist entries (dev-only, via `@lhci/cli`, expiry 2027-01-31, D104; OPERATOR_TASKS.md) and the `basic-ftp`/`tmp`/`zod` overrides; Dependabot (npm, Actions, Docker); `@meddleware/frontend-config` is a dev dependency (its audit F5).

## Part B documentation pass (2026-11-26)

Scope: every tracked file of the repository (63 files, 57 measured by the documentation standard's file measure, 3 excluded: the lockfile, `LICENSE` and the generated `docs/INTEROP.md`) read against the workspace's `docs/operations/DOCUMENTATION_STANDARD.md` and annotated (Part B Phase 1, the thirty-eighth, the seventh frontend app repository repository); the DOCS, RFC, IOP, PRIV and CONF lenses applied for the first time.
After: `npm run type-check`, `npm run lint`, `npm test` (69 passed), `npm run build`, `npm run check:bundle`, `npm run check:csp` and `npm run test:e2e` on Chromium (119 passed, the shared storage suite included). The documentation change is comment-only apart from what the findings above record: every built file is identical to the previous commit's once the scoped-style and chunk hashes are normalised.
**Not run here:** `npm ci` (the lock file asks for `@meddleware/access-gate-client` 0.0.14, which is published in Phase 5, so the checks ran against the installed packages), the four other browser projects, Lighthouse CI and the image build (they need the CI image, Docker or network access).

**Front matter (DOCS, RFC, IOP, PRIV and CONF lenses, added 2026-11-26):**

| Field | Value |
| --- | --- |
| Documentation status | ledger (workspace `docs/audit/DOCS_LEDGER.tsv`): 63 tracked files, 57 measured and meeting the standard, 3 excluded (the lockfile, `LICENSE` and the generated `docs/INTEROP.md`), the rest data |
| Required documents | README, CHANGELOG, SECURITY, CONTRIBUTING (added 2026-11-26), LICENSE (0BSD), CLAUDE.md, AGENTS.md: all present |
| Doc lints | `check-docs.mjs` (workspace) is the gate. The shared `eslint-plugin-jsdoc` fragment is switched on here after the Phase 5 release of `@meddleware/frontend-config` |
| Standards spoken | Content Security Policy (W3C), sent as a header; HTTP Strict Transport Security (RFC 6797); Web App Manifest (W3C); Robots Exclusion Protocol (RFC 9309) at /robots.txt; llms.txt (a community convention, not a formal standard); WCAG 2.2 level AA with AAA contrast (W3C), tested on every change; No cookie and no browser storage before an action, tested on every change; RFC 3339 timestamps; Wallet Standard (connects any compatible wallet, through @meddleware/wallet-adapter) (the list is `docs/INTEROP.md`, generated from the platform's interoperability map) |
| Deviations | none |
| Drafts relied on | none |
| Personal data | none held by this repository; the colour mode is the shared package's and is stored only after the visitor ticks "Remember on this device". The console reads public chain data and needs no wallet connection, so it holds no address or key. Nothing is stored before the visitor acts (the shared `e2e/storage.spec.ts` checks it) |
| Requests to other hosts | its own origin (and `/runtime-config.json`); the Sui full node of the chosen network (read-only: the treasury balance, the platform settings, the gates and the events); the read indexer when one is configured (display data only; the page falls back to the node). The explorer links are links a person follows, not requests the page makes |
| Dependencies and exit | the Sui full nodes, the optional read indexer, `@meddleware/access-gate-client`, `@meddleware/ui`, `wallet-adapter`, `web-utils` and the design tokens; the static-server image; Cloudflare; quay.io, Docker Hub and the self-hosted registry; GitHub Actions, npm, Sigstore, Trivy and Dependabot |
| Configuration | `VITE_NETWORK`, the optional `VITE_INDEXER_URL` (a machine-zone endpoint that `/runtime-config.json` may override) and the two documentation links, all documented in `.env.example`; none is a secret. A network with no recorded deployment is told to a person as "not available on <network>" with no setting named, and the technical cause of any failed read goes to the console once |

**B.RFC-3 Deviations:** none. **B.IOP:** the page is a static bundle that any static host can serve with the documented headers, and it holds no data a person could need to take away; the interfaces it consumes are the platform's published ones (`docs/INTEROP.md`). There is no written deprecation policy beyond the platform's rule that releases before mainnet are patch bumps with the changelog naming what broke.

## Section A — Invariant verification matrix

| # | Invariant | Enforced at | Proven by | Status |
| --- | --- | --- | --- | --- |
| I1 | Nothing is signed | no builder imports; wallet unused by components; `suiBoundary` lint | source; lint clean 2026-10-09 | HOLDS (F1) |
| I2 | Ids only from the recorded deployment; unknown network fails closed | `config.ts` `requireDeployment` | composable tests ("surfaces a missing deployment as an error"); live bundle read 2026-10-09 (only `0xd7ddaa94…`, `0x3f81489d…`) | HOLDS (F2) |
| I3 | Chain strings inert; links through helpers | no `v-html`; `ExplorerLink` | `explorer-url.test.ts` | HOLDS |
| I4 | A slower, older read never overwrites a newer one | `latest()` in every composable; reset on network change | composable tests | HOLDS (F4) |
| I5 | Treasury balance is the total | `useTreasury` | composable tests | HOLDS (F3) |
| I6 | Activity reads are bounded | ten calls of at most 100 events | source | HOLDS (code-only) |
| I7 | Look-alike packages cannot feed the console | exact types at `originalId` in access-gate-client | composable tests ("drops events of a look-alike package", "refuses an object that is not this package's PlatformConfig") | HOLDS |
| I8 | The commission recipient is shown in full | `OverviewTab`, `AccountsTab` (`:truncate="false"`) | source | HOLDS (code-only) — F7 |
| I9 | The unit tests run on every change and every release | none (`node-ci.yml` has no test step) | none | GAP — see F10 |

### Lens categories

| Lens | Category | Status |
| --- | --- | --- |
| SUI_CLIENT | Package-ID split | HOLDS — reads use `originalId` (types and events); the app has no call target |
| SUI_CLIENT | Read parsing and events | through access-gate-client — full normalised types, strict decoding, cursor paging, indexer https-only and size-bounded with full-node fallback |
| SUI_CLIENT | Network / chain binding | HOLDS (F2) — wallet-adapter's shared selector selects ids and client; the standalone build sets `VITE_NETWORK` once (testnet or mainnet); no signing, so no wallet chain |
| SUI_CLIENT | Value encoding | HOLDS — balance and prices stay `bigint`; `Number()` only inside display formatters (`AmountCell`, `AccountsTab`); addresses are shown from parsed objects |
| SUI_CLIENT | Execution result, funds in the PTB, capabilities, signature verification, dry-run, client-side publish | N/A — nothing is built, signed or executed |
| SUI_CLIENT | Chain-access layering | HOLDS — typed reads through access-gate-client; balance and epoch are generic framework reads (F8); `suiBoundary` lint |
| TS | Compiler strictness | HOLDS — `strict: true`, `vue-tsc --noEmit` in CI; `noUncheckedIndexedAccess` is not enabled (the app parses no untrusted data itself); `skipLibCheck: true` hides nothing in `src/` |
| TS | Assertions, validation, money, network I/O, dynamic code | HOLDS — no `any`, `!`, `eval` or `fetch` in `src/`; the one cast is `activeTab as keyof …` over a fixed tab map; the app makes no network call of its own |
| TS | Promise handling | HOLDS — the only empty `catch` (`useEpoch`) is commented and non-security (status bar shows "Epoch —") |
| TS | Strictness, exports, `files`, supply chain | HOLDS (F6) — `files` whitelist (`npm pack --dry-run` clean); `npm ci`; audit gate; the unit tests run in CI and both release gates (F10); `LICENSE` file present (F12) |
| VUE | Untrusted rendering | HOLDS (I3) |
| VUE | Colour & links | HOLDS (F11) — the unused rule is removed; `design-tokens-used.test.ts` forbids `--warning` as text |
| VUE | Build-time configuration | HOLDS — every variable in `.env.example`; defaults match the Dockerfile and README |
| VUE | Test hooks | N/A — none; no test mode exists |
| VUE | Signing UX | N/A — nothing is signed |
| VUE | Shared-wallet state | N/A — the wallet is not used; network switches reset every composable (I4) |
| VUE | Browser storage | N/A — none used |
| VUE | Lazy boundaries | N/A — no heavy SDK or wasm |
| VUE | Dual app / library | HOLDS — `TreasuryView` imports its own scoped `qt.css` and has no shell chrome |
| VUE | Estimates | HOLDS — amounts are read from the chain; the 4-digit display rounding is a formatter, not an estimate |
| IMG | Base images, build context, reproducible build, no secrets, runtime user, scan, SBOM and notices | HOLDS (F9) — digest-pinned `node:24-slim` and static-server 0.1.8 (0.1.7 in the 0.0.17 image); `.dockerignore` excludes `node_modules`, `dist`, `.git`, `.github`, `.env*.local`; `npm ci`; no secret in any `ARG`/`ENV`; Trivy before cosign; lockfile in the image; `/THIRD_PARTY_LICENSES` served |
| IMG | Verification command | HOLDS — this repository publishes no command; the cluster check pins `docker-publish.yml@refs/tags/v` (F15, RESOLVED 2026-10-18) |
| IMG | Deployment pinning | HOLDS — digest in `config/images.yaml` and the overlay; the base manifest's tag label (`0.1.0`) is overridden by the overlay digest and is cosmetic |

## Section B — Supply-chain, publish-authority & capability matrix

### B.1 Dependency & CVE risk

| Dependency | Pinned version | Liveness dependency? | CVE / audit status | Notes |
| --- | --- | --- | --- | --- |
| `@meddleware/access-gate-client` | `^0.0.9` (installed 0.0.9) | every read | clean 2026-10-18 | latest |
| `@meddleware/wallet-adapter` | peer `>=0.0.12 <0.2.0`; dev `^0.0.17` | client | own audit | host's copy |
| `@meddleware/ui` / `design-tokens` / `eslint-config` | `^0.1.31` / `^0.1.10` / `^0.0.2` | UI | own audits | latest published |
| `@mysten/sui` | `^2.36.0` (installed 2.36.0) | reads | `npm audit` gate 2026-10-09: only the allowlisted advisory | one copy (`npm ls`); ADR-0001 baseline `^2.33.1` |
| Vue / Vite / TypeScript / vitest | 3.5.43 / 8.3 / 6.0.3 / 5.0.3 (plugin-vue 6.0.9, vue-tsc 3.3.x) | build | clean | TypeScript 7 and vitest 5-major follow-ups declined (decision); Node 24 LTS |
| Sui full node | public gRPC (wallet-adapter) | every panel | Mysten | fails closed (each panel shows its error) |
| Read-indexer (`sui-indexer.meddleware.co.uk`) | https, optional `VITE_INDEXER_URL` | activity feed | own audit | display data; falls back to the full node after 3 s |
| `static-server` / `node:24-slim` | 0.1.8 / digest-pinned | runtime / build | Trivy at release (F9); Go 1.26.9 | — |
| dev tooling | lockfile | no | GHSA-vfj7-8cjw-p6xm allowlisted to 2027-01-01 | TS lens B.TS-3 |

Shared-dependency matrix (TS lens): `@mysten/sui` dep `^2.33.2` (baseline `^2.33.1`, within range);
`vue` dep `^3.5.43`; `typescript` dev `~6.0.0`; `vitest` dev `~5.0.2`; `@mysten/wallet-standard`,
`@mysten/walrus`, `@mysten/walrus-wasm`, `@mysten/seal`, `@mysten/bcs`: not used. First-party ranges
are `^0.0.x` (exact) or `^0.1.x` (ui, which resolves to the latest published); no `~0.0.x`; the
wallet-adapter peer range is `>=0.0.12 <0.2.0`, no `legacy-peer-deps`.

Install-time code (TS B.TS-2): the lockfile has one lifecycle script, `fsevents` 2.3.3 (dev, optional,
macOS only); no `allowScripts`, no `overrides`; no `prepare`/`postinstall` in `package.json`. `files`:
`src`, `index.html`, `vite.config.ts`, `tsconfig.json` (plus `CHANGELOG.md` and `LICENSE`, both present from 0.0.18).

### B.2 Publish authority, capabilities & secret custody

| Authority / secret | Where held | Custody | Gates | Rotation |
| --- | --- | --- | --- | --- |
| npm publish | GitHub Actions | OIDC + provenance; opt-in `NPM_PUBLISH` | library | n/a |
| `QUAY_TOKEN`, `DOCKERHUB_TOKEN` | GitHub secrets | long-lived robot accounts (inventory: `OPERATOR_TASKS.md`) | image push | F16 |
| image signing | GitHub Actions | cosign keyless | images | n/a |

The app holds no key and no capability.

CI & release integrity: actions pinned by SHA (workflows read 2026-10-09); explicit `permissions:` per
workflow and job (`id-token`/`attestations` only on the merge-and-sign job, `id-token` only on the npm
publish job); OIDC publish with a tag == version check and an idempotent registry check; npm client
pinned (`npm@11.20.0`); image release = full CI via `workflow_call` + Trivy + cosign + SPDX SBOM
attestation + provenance, multi-arch signed at the merged index digest, no `continue-on-error` on the
public path (F9; the CI workflow runs the tests, F10; the npm gate calls it, F14); `npm ci`
everywhere; audit gate in CI and the npm job; Dependabot weekly and grouped for npm, Docker and Actions
(`.github/dependabot.yml`); no test-only build mode exists, so there is nothing to scan for; no job
spends real funds.

### B.VUE-1 Hosting headers

Live headers on `treasury.meddleware.co.uk`, read 2026-10-09: `Content-Security-Policy` (`default-src
'self'`, `script-src 'self' 'nonce-…'`, `style-src 'self' 'unsafe-inline'`, `connect-src 'self' https:`,
`img-src 'self' data: blob: https:`, `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`,
`frame-ancestors 'self'`, `upgrade-insecure-requests`), `Strict-Transport-Security` (1 year,
includeSubDomains), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`,
`Permissions-Policy`, `X-Frame-Options: SAMEORIGIN`. The CSP is static-server's
(`CONTENT_SECURITY_POLICY` from the `CSP` build argument); there is no static host and no `_headers`
file. `'unsafe-inline'` is for styles only; the build emits no inline script. The blanket `https:` in
`connect-src` and `img-src` is F13. Framing is `'self'` only; the dashboard embeds the view as a
component, not a frame.

### B.VUE-2 Build inputs and artifacts / IMG

`node:24-slim@sha256:0e0ff40c…` builder and `static-server:0.1.8@sha256:e32cf42b…4000` runtime (0.0.18; the 0.0.17 image carried 0.1.7), both
digest-pinned (Dependabot Docker group); `npm ci`; `.dockerignore` excludes local installs, build output,
VCS data and every `.env*.local`; `npm run build && npm run licenses` run in the build stage; the runtime
stage copies `dist` and the lockfile only; `USER 65534:65534`; no secret in any `ARG`/`ENV` (the build
args are the public `VITE_NETWORK` and `VITE_INDEXER_URL` values and the CSP); production sourcemaps are
not emitted (Vite default); the deployment is read-only root, `runAsNonRoot` uid 65534, no privilege
escalation, all capabilities dropped, `RuntimeDefault` seccomp, `automountServiceAccountToken: false`,
readiness and liveness probes on `/`, requests 5m/16Mi and limits 100m/48Mi; digest `sha256:d9a2f3aa…8b21`
(0.0.18; 0.0.17 was `sha256:8e155ce3…`) in both `config/images.yaml` and the overlay; cosign signature verified 2026-10-09 (0.0.17) and 2026-10-18 (0.0.18) (F15). Not run: a
Trivy *config* scan of the Dockerfile and manifests (F9).

### B.SC-1 ID-constant trace

| Location | Network | Value | original-id or published-at | Matches the latest on-chain version |
| --- | --- | --- | --- | --- |
| access-gate-client 0.0.8 `deployments` (resolved from npm at build; the only source) | testnet | `access_gate` `0xd7ddaa94…88c9` | both (fresh publication 2026-10-09); the app uses `originalId` only | Y — access-gate-sui commit `7906954`; live bundle read 2026-10-09 |
| same | testnet | PlatformConfig `0x3f81489d…e7b5` | n/a (shared object) | Y — same bundle read |
| any `VITE_*`, `src/` literal, `.env.example` | any | none | — | Y — grep finds no 0x id in `src/` |
| mainnet, localnet | — | none recorded | — | n/a — `accessGateDeployment` throws; each composable reports it |

### B.SC-2 Coupling table

| Move function / event | Reader (access-gate-client) | Test asserting type and fields |
| --- | --- | --- |
| `PlatformConfig` object | `fetchPlatformConfig` | `composables.test.ts` (recorded id; foreign object refused); client tests and weekly schema-drift suite |
| `AdminCap` / `Gate` objects | `fetchAdminCaps`, `fetchGate` | `composables.test.ts` (paging; unreadable gate left out); client tests |
| `AccessMinted` / `AccessConsumed` events | `listAccessGateEvents` | `composables.test.ts` (consumer vs recipient, look-alike package dropped, paging); client strict-decode tests |

## Section C — Test-coverage & hermetic/live split

### C.1 Coverage grade — B (27/27, 2026-10-18)

Vitest 5.0.3, 3 files: `composables.test.ts` (activity, platform config, gates, treasury balance),
`explorer-url.test.ts` and `design-tokens-used.test.ts` (no `--warning` text colour, tokens exist; F11). Activity merge and decoding through the real client, gate discovery and its
failure paths, platform config, explorer links, and the treasury balance (total, ordering, clearing).
No component tests (the tabs hold formatting only) and no Playwright suite. Gating variables: none; the
suite is hermetic. The suite runs in `node-ci.yml`, so in the image release and the npm job (F10, F14).

### C.2 Hermetic vs. live paths

| Path | Hermetic? | Deferred to | Tracking |
| --- | --- | --- | --- |
| Composables over a mocked core client | yes | — | `npm test` |
| Live reads | no | testnet | access-gate-client `GRPC_TESTNET` read and drift suites (PASS 2026-10-09 against the new package); live bundle and headers read 2026-10-09 |
| Browser contrast (axe) of this app's own screens | no | `@meddleware/ui` gallery covers shared components only | F11 (the static guard is hermetic) |

## Section D — Deployment-readiness gates

### pre-localnet

- [x] builds; type-check, three linters, unit tests green (2026-10-09); no secrets in source
- [x] no `v-html`; every dynamic link through `ExplorerLink`/`safeHref`; no secret `VITE_*`
- [x] `VITE_*` inventory complete and matching `.env.example`

### pre-testnet

- [x] deployed with digest pinning; CSP and HSTS verified live 2026-10-09 and again on 0.0.18 on 2026-10-18 (`curl -I`: CSP, HSTS, `nosniff`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`)
- [x] `SECURITY.md` present and accurate (F5)
- [x] image: digest-pinned bases, non-root, restricted pod, probes and limits, deployed by digest, signed with SBOM and provenance, scanned before signing (F9)
- [x] consumed IDs are the latest on-chain version — live bundle carries `0xd7ddaa94…` and `0x3f81489d…` only (B.SC-1)
- [x] every test project runs in CI — F10 (`node-ci.yml` `npm test` since `fd41da4`; `npm-publish.yml` `verify` calls it from 0.0.18; commit `518e0d1`)
- [x] colour: no warning text below AA on the light theme — F11 (unused `.dao-notice` removed; `tests/design-tokens-used.test.ts`; 0.0.18, commit `518e0d1`)

### pre-mainnet

- [x] the Overview, Accounts and Activity tabs are swept with loaded data (an end-to-end build with a stub chain) — F19 (0.0.26)
- [ ] `access_gate` mainnet deployment recorded in access-gate-client, then a release — mainnet-blocked
- [x] CSP and HSTS on the one hosting path (B.VUE-1)
- [ ] registry credential inventory and rotation (F16) — `OPERATOR_TASKS.md` "Image registry credentials"
- [ ] re-review if signing is ever added — standing condition
- [ ] external review (ADR-0009 gate G4: not a launch gate; covered by redeploy and the audit pass) — maintainer item (`OPERATOR_TASKS.md` "Funding, grants and an external audit")

## Cross-project themes

- **Supply chain & release integrity** — lockfile (also shipped in the image); first-party libraries at
  their latest versions; signed images with SBOM and provenance, Trivy before signing, SHA-pinned
  actions, grouped Dependabot; expiring audit allowlist; publish authority in B.2.
- **Wire-format coupling** — none here: events and objects are decoded in access-gate-client.
- **On-chain-truth boundary** — read-only; amounts are formatted for display only.
- **Deployment readiness** — Section D.
- **Chain-access layering** — typed reads through access-gate-client; the balance and epoch reads are the
  only direct core calls (F8); the `suiBoundary` lint enforces the rest. IDs consumed: B.SC-1.

## Normative requirements (MUST / MUST NOT)

- **SC-M1–SC-M10** — hold through access-gate-client (SC-M3, SC-M6 to SC-M9 are N/A: nothing is signed
  or executed). SC-M1: reads use `originalId` from the recorded deployment. SC-M5: network, ids and
  client follow one selector; missing ids fail closed.
- **TS-M1–TS-M9** — hold. TS-M9: `@mysten/sui` is a single copy; wallet-adapter is a peer. The lens's
  Section C rule that every test project runs in CI is met (F10, 0.0.18).
- **VUE-M1–VUE-M9** — hold (VUE-M3, M4, M5, M6, M7 N/A: no test hooks, signing, wallet state or
  storage); the *Colour & links* category holds (F11 fixed in 0.0.18).
- **IMG-M1–IMG-M8** — hold; IMG-M8 holds: no command is published here and the cluster check pins the publish workflow and tag refs (F15, RESOLVED 2026-10-18).

## Implementation suggestions (SHOULD / MAY)

- MAY format amounts with exact bigint arithmetic (`AmountCell`, `AccountsTab` round
  `Number(mist) / 1e9` to 4 decimals — display only, imprecise above 2^53 MIST).
- SHOULD remove the unused `useWallet` shim from `src/wallet.ts` (it requests the
  `sui:signPersonalMessage` feature, which suggests a signing path that does not exist).
- MAY add component tests for the three tabs (formatting and empty states).
- MAY run a Trivy configuration scan of the Dockerfile and manifests in CI.

## Open questions (`OQ#`)

None.

## Risks

- **Full-node and indexer liveness** — panels show their own errors when reads fail.
- **Registry tokens** — long-lived robot tokens for image pushes (F16).
- **Third-party UI packages** — the console trusts ui, wallet-adapter and access-gate-client at the
  versions the lockfile pins; their audits are separate.

## Re-verification log

- 2026-09-30 — B3: reads, events and ids through access-gate-client; `.env.example` added (no audit
  yet).
- 2026-10-03 — first full pass under AUDIT_TEMPLATE.md + SUI_CLIENT + TS + VUE + IMG (Phase 7). F3–F6
  RESOLVED in 0.0.10 (with access-gate-client 0.0.4 and wallet-adapter dev 0.0.13). Counts: 12/12.
- 2026-10-03 — 0.0.11: the footer's docs and dev links pointed at pages that do not exist (`/treasury/` on both sites); they now open the new Treasury docs section and the Access Gate developer guide (docs audit F12). Deployed; live sweep clean.
- 2026-10-08 — Lens dates reconciled with the registry (`check-template-dates.mjs`): base 2026-10-08, and SUI_CLIENT/GO 2026-10-08 and TS 2026-10-03 where cited. The changes (AUTH/PLATFORM/MCP/DB registered, the GO token row moved to AUTH, JSR in trusted publishing, layered injection guards) alter no disposition here.
- 2026-10-09 — re-verified against 0.0.17 (releases 0.0.12 to 0.0.17): every finding re-checked against the
  code, tests, workflows, manifests and the live site. Template dates now cite the registry (VUE, TS, IMG
  2026-10-08), with the new VUE *Colour & links* category and the IMG extensions applied. Front matter
  gained the lens fields (build tool, hosting, VITE_* inventory, images, base images, runtime user) and a
  current deployment status (0.0.17, `sha256:8e155ce3…`, access_gate `0xd7ddaa94…`). F1 to F6 re-confirmed
  (F2 evidence: live bundle ids). New: F7 (treasury address in full, RESOLVED 0.0.13), F8 (direct
  balance and epoch reads, ADJUDICATED), F9 (release gate, Trivy, lockfile, notices, `USER 65534`,
  RESOLVED 0.0.16–0.0.17), F10 (unit tests not run in CI or the release gate since `9df71b7`,
  DEFERRED), F11 (`--warning` as text in an unused rule, DEFERRED; design-tokens F10), F12 (no
  `LICENSE` file, DEFERRED), F13 (blanket `connect-src`, ACCEPTED-RISK), F14 (npm gate subset,
  ACCEPTED-RISK), F15 (cosign identity, ACCEPTED-RISK), F16 (registry credentials, DEFERRED
  maintainer). Section A gained I7 to I9 and the lens categories; B.SC-1, B.SC-2 and the shared-dependency
  matrix added; D gates updated. Counts: 16 findings — 6 RESOLVED (F3–F7, F9), 2 Positive (F1, F2),
  1 ADJUDICATED (F8), 3 ACCEPTED-RISK (F13–F15), 4 DEFERRED (F10–F12 next patch; F16 maintainer);
  tests 12/12, `vue-tsc`, three linters and the audit gate green.
- 2026-10-18 — fix wave, 0.0.18 (commit `518e0d1`): dependencies `@meddleware/access-gate-client` ^0.0.9,
  `@meddleware/design-tokens` ^0.1.10, `@mysten/sui` ^2.36.0; image base static-server 0.1.8
  (`sha256:e32cf42b…4000`, digest read from quay.io 2026-10-18). F10 RESOLVED (`node-ci.yml` runs
  `npm test` since `fd41da4`; the `docker-publish.yml` comment is now accurate), F11 RESOLVED (unused
  `.dao-notice` rule removed; `tests/design-tokens-used.test.ts`), F12 RESOLVED (`LICENSE`, 0BSD),
  F14 RESOLVED (`npm-publish.yml` `verify` calls `node-ci.yml`); `CHANGELOG.md` created (the `files` list
  named it). F13 stays ACCEPTED-RISK (the allowed hosts are operator-configured per network; no single
  fix without breaking white-label builds), F15 was ACCEPTED-RISK at this point (the single fix is a
  workspace `verify-digests.sh` change — outside this repository; made later the same day, see the last entry),
  F16 stays the maintainer item. Counts: 16 findings — 10 RESOLVED (F3–F7, F9–F12, F14), 2 Positive
  (F1, F2), 1 ADJUDICATED (F8), 2 ACCEPTED-RISK (F13, F15; F15 superseded by the last entry), 1 DEFERRED (F16, maintainer). Tests 27/27,
  type-check, all three linters, build, licence check and the audit gate pass.
- 2026-10-18 — released and deployed (`v0.0.18` = `5f07179`, `0.0.18@sha256:d9a2f3aa27cb041d8fd69558a7cbd904331b58b15e2c4f9ecf42a17621c88b21`), verified live. Cosign keyless signature verified against the workflow-anchored identity (`verify-digests.sh` 16/16); published to npm and as an image; rollout (`apply.sh treasury-ui`) succeeded; the page loads in headless Chromium with no console errors or CSP violations, headers present (re-read with `curl -I`), and the live bundle carries only the current ids. F16, the mainnet and external-review gates unchanged.
- 2026-10-18 — F15 (cosign identity) RESOLVED: the default identity in `bootstrap/images/verify-digests.sh` is now workflow-anchored (`^https://github\.com/meddleware-org/${name}/\.github/workflows/docker-publish\.yml@refs/tags/v`); all 16 deployed and contingency images verified valid against it (`STRICT=0 bash bootstrap/images/verify-digests.sh`). This repository publishes no verify command, so nothing else remained. Counts: 16 findings — 11 RESOLVED (F3–F7, F9–F12, F14, F15), 2 Positive (F1, F2), 1 ADJUDICATED (F8), 1 ACCEPTED-RISK (F13), 1 DEFERRED (F16, maintainer).
- 2026-10-19 — dependency-bot status checked (read-only): `.github/dependabot.yml` carries the `ignore` rules and the repository has no open Dependabot pull requests (`gh pr list`, 2026-10-19). Versions, findings and gates were not re-examined in this pass.
  - `Dockerfile` on GitHub `main` now pins the `static-server` base at `0.1.9@sha256:af6cc284…edc72` (merged Dependabot docker PR); this repo was not re-released or redeployed for it, so the deployed image is still built on the 0.1.8 base (the stock default CSP added in 0.1.9 is replaced by this repo's own `CONTENT_SECURITY_POLICY`).
  - Dependabot policy encoded in .github/dependabot.yml (majors declined); open PRs merged 2026-10-19
  - `docker-publish.yml`: the private rebuild jobs are replaced by one `mirror-private` job that copies the published quay.io image (and its cosign artifacts) to the self-hosted registry by digest and fails unless the digest and the signature match (build once, promote by digest; committed locally, not yet released; the `PRIVATE_REGISTRY_*` credentials are still unset).
- 2026-10-22 (audit close-out) — release 0.0.20 (`v0.0.20` = `c3dc501`; `Publish (Docker)` succeeded). Image base: static-server 0.1.11 (Go 1.26.10 standard library, CVE-2026-111943, so the scan-before-sign gate passes; static-server F13). 0.0.19 (`683011b`) took `@meddleware/access-gate-client` `^0.0.10` (a stale indexer head page, `polledAt` older than 60 s, now falls back to the node; sui-indexer F19). No disposition change. Not re-run in this pass: the unit tests, the build and the audit gate (the tag's own CI and publish runs succeeded).
- 2026-10-24 — machine-zone readiness (workspace ADR-0005, C1z): endpoints read through `@meddleware/ui` `withRuntimeEnv`, loaded from a same-origin `/runtime-config.json` (strict key allowlist, https-only, no credentials/query/fragment; a missing, non-JSON or invalid file keeps the build values) before the app modules load; own `robots.txt` and `llms.txt`. Verified: one build served by static-server 0.1.11 with and without the file calls the configured indexer / falls back, 0 CSP violations, 0 page errors (headless Chromium).
- 2026-11-01 — frontend-wave delta review of 0.0.22 to 0.0.24. Read the shared chain context and the read composables, the three tabs, the build configuration, the workflows and the tests; ran the gates and the five-browser suite with the CI font (230 passed in 5.2 minutes). Found and fixed F17 (a network change during the first load left the new network blank: the shared loader joined the old load; 4 new tests) and F18 (a CI comment described an e2e mode this console does not have); recorded F19 (the sweep covers empty and error states only: DEFERRED with the exact remediation) and F20–F21 as Positive. The release tool's bare "re-verified" marks were reworded to "released". `**Template:**` dates reconciled to the 2026-11-01 registry (TS/VUE changes add rows; the VUE colour row moved to A11Y, applied in full here) with no disposition change.
- 2026-11-06 — F19 RESOLVED (0.0.26). Added the end-to-end build mode with a stub chain (see F19 for the design) and swept the three tabs with data, the Activity tab's second page and the three tabs with the node down: 7 states × 10 looks, reflow, text size, forced colours, reduced motion and keyboard on five browser projects with the CI font — 545 tests passed (`E2E_BROWSERS=all`), plus 4 smoke tests per project (data shown, paging, error shown). Unit tests: 31 (the new `e2e-data.test.ts` parses the stub with the client's parsers). Also ran lint, type-check, the production build, `check:bundle` (4 files clean), the `VITE_E2E=1` production-build refusal and `npm pack --dry-run` (no e2e file). The stub needed no change in `@meddleware/wallet-adapter`, which the F19 text had assumed. Counts: F19 moves from DEFERRED to RESOLVED; the Section D pre-mainnet box is ticked. F18's remark that this app has no such mode is the history of 0.0.25.
- 2026-11-07 — mainnet-readiness sweep (0.0.27). **Wording and audience (D117):** the Overview showed "ckpt 90000" and the Activity table a "Block" column with "#90000"; they now read "checkpoint 90000" and "Checkpoint" with an explanation of what a checkpoint is (a finalised batch of Sui transactions, numbered in order), and the line above the table says from which checkpoint events are listed. The commission no longer shows "(20 bps)"; "Accesses minted/consumed" are "Passes sold/used", "Active gates" is "Gates" (it counts paused gates too), "PlatformConfig not loaded." is "No platform settings to show yet.", the event labels are "Access sold/used" on both tabs; the package author and LICENSE spell "Meddleware". **Availability and failures:** raw client errors reached the page (`errorMessage(e)`); `src/availability.ts` now words them: a network with no recorded `access_gate` deployment reads "The treasury is not available on <network>. Switch to <networks from `ACCESS_GATE_DEPLOYMENTS`>." and `TreasuryView` shows that instead of the tabs (`requireDeployment` throws `NotDeployedError`); any other failed read reads "The treasury cannot be read right now. Try again later." and the cause goes to the console once (`plainFailure`, `logCause`; the epoch read, which is non-fatal, logs a warning). A failed read of the revenue sources, the balance or the platform settings was invisible (an empty list or a dash) and is now shown. When the read-index is configured but unusable, the feed still lists events from the node (`indexerError`) and a note says "The event index is not available right now, so only recent events are listed."; an unconfigured index is by design and says nothing. Checked and found not real: no `br`, `b`, inline style or click handler on a non-interactive element; tables have captions and `th scope`; heading levels (hidden h1, h2, panel h3); no `public/CNAME`, `_headers` or `_redirects`; no "operator", "coming soon" or build variable in any template. **Shared tooling:** `@meddleware/frontend-config` 0.0.7 (`mw-audit-gate`, `mw-third-party-licenses`, `mw-check-csp-inline`, `mw-sync`; `.github/audit-gate.mjs` and `scripts/third-party-licenses.mjs` deleted; `"meddleware": { kind: app, csp: chain, lhci: true }`, the allowlist equals the lhci template), `meddlewareApp` / `vueTestConfig` / the `vue-app` tsconfig base (the e2e build mode and its stub chain unchanged), `@meddleware/ui` 0.1.40 (`AppToolShell`, network badge kept in the `actions` slot; the developer link keeps the developer site's Sui landing page because that site has no treasury page), `@meddleware/web-utils` 0.0.3, `@meddleware/wallet-adapter` 0.0.22 (`useNetwork().explorerNetwork`, `selectBuiltNetwork`); the peer range is now `>=0.0.22 <0.2.0` (FU-0070: the dashboard must take it). New: `check:csp` in CI and the Dockerfile, `mw-sync --check` in CI. **Verified:** `vue-tsc` clean; stylelint, eslint and html-validate clean without disabled rules; 9 test files, 59 tests (new: shell, availability messages and the logged cause, the indexer note, the tabs' wording and errors, wording of every template and the page head); `vite build`, `check-prod-bundle` (4 files clean), `check:csp`, `check:licenses` (50 production packages), `mw-audit-gate` (0 not allowlisted; the two `extract-zip` entries still match, FU-0060), `mw-sync --check` ok, Lighthouse CI passed; five-browser Playwright suite with the CI font, 545 passed in 22.1 minutes (the same 545 as 0.0.26: 7 states with data and with the node down, plus the smoke tests). No finding changed status.
- 2026-11-08 — brand mark and de-enshittification (0.0.28). **Brand:** the header's `AppToolShell` (`@meddleware/ui` 0.1.41) shows the company mark (the Kopimi "K", `BrandMark`) beside "Treasury"; the shell already fitted, so nothing was hand-built (the network badge stays in the `actions` slot). The app's own `public/favicon.svg` and the `<link rel="icon">` in `index.html` are deleted; `meddlewareApp({ name: 'Treasury' })` (`@meddleware/frontend-config` 0.0.8) emits `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` and `site.webmanifest` and injects the links. The footer's copyright line is unchanged. **Shell links:** the developer site now has a Treasury page (`dev-site/docs/sui/treasury/`), so the explicit `https://meddleware.dev/sui/` landing-page link is removed and the shell's default for slug `treasury` (`https://meddleware.dev/sui/treasury/`) applies; `VITE_DEV_URL` still overrides it (the `.env.example` example is updated). **De-enshittification:** grepped `src`, `index.html`, `public`, `README.md`, `e2e` and the Dockerfile for font hosts, `@fontsource`, CDNs, gravatar, analytics, gtag and plausible: none. The only outside origins are the Sui full nodes, the optional read-index and the explorers, and the Meddleware sites. `DO_NOT_TRACK: "1"` is added to the `env:` of all three workflows. `@meddleware/web-utils` ^0.0.4. **Verified:** `vue-tsc` clean; stylelint, eslint and html-validate clean; 10 test files, 67 tests (new: the mark in the header, the developer link is the Treasury page, no icon of the app's own, and `tests/dist.test.ts` over the built `dist/` with `REQUIRE_DIST=1`: the icon set and manifest name, one icon, apple-touch-icon and manifest link in `index.html`, no font file or font host, no third-party script/style/image/`url()` load, and no origin beyond this site, the explorers and the protocol endpoints; added to CI after the build); `vite build` emits the icon set; `check:csp`, `check-prod-bundle` (4 files clean), `check:licenses` (51 production packages), `mw-audit-gate` (0 not allowlisted), `mw-sync --check` ok; Lighthouse CI assertions pass (one existing performance warning); five-browser Playwright suite with the CI font, 545 passed in 17.8 minutes. No finding changed status.
- 2026-11-26 — Part B documentation pass: read every tracked file against the documentation standard and annotated it (57 measured files meet it); recorded F22 (documentation drift, RESOLVED); applied the RFC, IOP, PRIV and CONF lenses for the first time (front matter in the Part B section); `npm run type-check`, `npm run lint`, `npm test` (69 passed), `npm run build`, `npm run check:bundle`, `npm run check:csp` and `npm run test:e2e` on Chromium (119 passed, the shared storage suite included); the built bundle is unchanged.

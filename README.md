<p align="center">
  <a href="https://sorri.world">
    <img src="./assets/sorri-hero-banner.gif?v=2" alt="Sorri Systems - Proof-Carrying Verification" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/SorriSystems/vouchd"><img src="https://img.shields.io/badge/flagship-vouchd-2563EB?style=flat-square&labelColor=111114" alt="Flagship: vouchd" /></a>
  <a href="https://github.com/SorriSystems/vouchd/blob/main/Vouch/HygieneCheck.lean"><img src="https://img.shields.io/badge/lean_4_kernel-274_theorems_%7C_0_sorry-059669?style=flat-square&labelColor=111114" alt="274 theorems, 0 sorry" /></a>
  <a href="https://github.com/SorriSystems/vouchd/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/warm_eval-0.65_ms-111114?style=flat-square&labelColor=09090B" alt="0.65 ms warm eval" /></a>
  <a href="https://sorri.world"><img src="https://img.shields.io/badge/site-sorri.world-2563EB?style=flat-square&labelColor=111114" alt="Website: sorri.world" /></a>
</p>

---

### What We Build

**Sorri Systems** builds proof-carrying execution verification for AI agents in Lean 4.

Autonomous coding agents operate over opaque reasoning traces and routinely claim tests passed, files stayed in scope, or commands succeeded when OS state says otherwise. Rather than trying to interpret internal chain-of-thought, our engine verifies real execution boundaries: SHA-256 hash-chained tool traces, `O(N)` OS disk reconciliation, certified task contracts, and injective plain-English receipts compiled to native Lean 4 binaries.

We follow an **open-core engine model**: the Lean 4 proof kernel, formal verification library, Policy IR compiler, examples, and native `--serve` verifier binary are open source under Apache-2.0 so anyone can audit the proofs and build custom harnesses on top. Sorri Systems' inline IDE agent plugin (Claude Code, Antigravity, Grok Build / Cursor hooks, out-of-band receipts, and Proof Inspector UI) is proprietary tooling currently **in private development** on top of the open engine.

---

### Flagship Open-Source Engine: [`vouchd`](https://github.com/SorriSystems/vouchd)

A zero-dependency Lean 4 proof engine (`0` external Lake packages) and native NDJSON verification binary (`vouchd --serve`).

| Property | Verified Baseline (`v0.4.3`) |
| :--- | :--- |
| **Formal Kernel Surface** | `274` Lean 4.37 theorems (`225` core + `49` examples, `0 sorry`, `0` opaque/partial/unsafe defs) |
| **Axiom Footprint & Replay** | Strictly `[propext, Classical.choice, Quot.sound]` enforced on every `lake build`, plus independent `.olean` kernel replay (`lake exe replaycheck`, `100,054` constants) |
| **Warm Daemon Latency** | `0.65 ms` (`10` events) / `5.19 ms` (`100` events) / `51.2 ms` (`1,000` events; `12.3 ms` `+5` O(delta) append) via `--serve` |
| **OS Disk Reconciliation** | Pre-canonicalized `O(N)` `Std.HashMap` diff (`4.75 ms` for `100` files, `224.0 ms` for `5,000` files; `84.5 ms` w/ 13 ignored prefixes, `6.24x` faster) |
| **Cryptographic Trace Chain** | Pure-Lean FIPS 180-4 SHA-256 (`vd-v2` proved-injective preimages, `O(|delta|)` suffix verification, `6/6` NIST vectors) |
| **Plain-English Receipts** | Proved injective, control-char-free rendering (`renderTraceReceipt_injective`) |
| **Testing & Distribution** | `69/69` `lake build` + independent `.olean` kernel replay + 4 CLI fixtures passing across Ubuntu, macOS, and Windows CI; prebuilt `v0.4.3` binaries + `SHA256SUMS.txt` live on [GitHub Releases](https://github.com/SorriSystems/vouchd/releases/tag/v0.4.3); no third-party audit yet |
| **Inline IDE Plugin** | **Closed Beta Signup Open ([sorri.world/beta](https://sorri.world/beta))** - zero-compile `v0.4.3` binary install, persistent warm auto-daemon (`4.10 ms` IPC, `16.2x` faster than cold spawn), multi-host hook adapter (Antigravity, Claude Code, Grok Build / Cursor), turn-scoped multi-turn sessions, pre-turn frozen `.gitignore`/`.vouchdignore`/`.vouchd.json` E4 policies (`allowedDirs`, `forbiddenPaths`, `forbiddenCommands`, `requireCleanProofBuild`), shell test capture, offline Ed25519 device-bound holder licensing + Ed25519-signed PR receipts, multi-turn SEP-1865 inspector, closed-source beta packager + live 3-host dogfooding (`135/135` local tests across `29` suites) |

---

### Engineering Standards

- **Compile-time hygiene gate:** Every `lake build` runs `Vouch.HygieneCheck`, blocking `sorryAx`, `native_decide`, `partial`/`unsafe`/`opaque` defs, custom axioms, and unlinked proof fields.
- **Explicit TCB boundaries:** Every repository separates mathematically proved kernel properties from the explicit trusted computing base ([SECURITY.md](https://github.com/SorriSystems/vouchd/blob/main/SECURITY.md)).
- **Fail-closed by default:** Tampered hash chains, unattested shell-bypass disk writes, malformed JSON payloads, and exposed credentials halt verification with exit code `2`.
- **Reproducible native binaries:** Built directly from Lean 4 with zero external dependencies and verified via `./scripts/build-and-test.sh`.

---

<p align="center">
  <img src="./assets/sorri-pfp-loop.gif" alt="Sorri Systems Mark" width="44" height="44" /><br />
  <sub>
    <a href="https://github.com/SorriSystems/vouchd">vouchd</a> &middot;
    <a href="https://sorri.world/docs">Docs</a> &middot;
    <a href="https://sorri.world/security">Security &amp; TCB</a> &middot;
    <a href="https://sorri.world/changelog">Changelog</a> &middot;
    <a href="https://sorri.world">sorri.world</a>
  </sub>
</p>

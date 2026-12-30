# h4-labs

Open-source defensive security and DFIR tools maintained by [@h4sec](https://github.com/h4sec).

## Active Tools & Research

| Repository | Release | What It Does |
|---|---|---|
| [`bundletrace`](https://github.com/h4-labs/bundletrace) | `v0.14.1` | Offline deterministic Rust (`oxc 0.164.0`) analyzer unifying Layer-1 Electron binary checks (Fuse v1, `CVE-2026-70597`, PE Authenticode, Mach-O `LC_CODE_SIGNATURE`/Hardened Runtime/entitlements), pre-build `package.json`/Electron Forge/`electron-builder` audits, lockfile integrity/provenance (`npm`/`pnpm`/`yarn`) + `.npmrc`/`.yarnrc.yml` hygiene, lifecycle-script & obfuscation heuristics, URL fragment + modern secret redaction, zip-ratio defense-in-depth, and Layer-2 JS/ASAR/VSIX/CRX/HAR analysis — emitting CycloneDX 1.7 (SBOM+CBOM+SaaS-BOM+VEX), OpenVEX v0.2.0, SPDX 2.3, OpenAPI 3.1, SARIF 2.1.0, `--osv-dir` offline advisories (13 curated CVEs + conservative reachability), EU CRA readiness, `.bundletrace.yaml` policies, `--baseline` CI gating, and zero-CDN HTML ([113-artifact corpus + 22/22 2-layer matrix](https://h4-labs.github.io/bundletrace/)). |
| [`blood-sbom`](https://github.com/h4-labs/blood-sbom) | `v0.6.0` | Pure-Blood (`0.0.27`, `9,798` LOC, `deps: []`, `caps: []` core; `caps: [.Fs, .Stdio, .Env]` CLI) supply-chain SBOM, CBOM, OpenVEX, cross-file call-graph reachability, per-package AST least-privilege (`fix-caps`), archive & binary auditor + read-only stdio MCP server (**8** tools): parses `workspace.blood`/`package.blood`/`package.lock`/`thorn.lock` (`BSBOM-DRIFT-001..004`, `BSBOM-GRANT-001`, `Ffi.archives`), traces `pub`/`@export` BFS witness chains (`BSBOM-REACH-001`), inspects TAR/TAR.GZ/TAR.ZST/ZIP/Unix `ar` (`.a`) archives, classifies ELF64 `.dynsym` / Mach-O 64 `LC_SYMTAB` / PE32+ IAT native risk & OpenSSL CBOM symbols, enforces JSON `--policy` + `--baseline` SARIF fingerprints + `--exclude`, diffs snapshots / CycloneDX 1.5–1.7 / SPDX 3.0.1, emits CycloneDX 1.6 (+ CBOM) / SPDX 3.0.1 / OpenVEX v0.2.0 / SARIF 2.1.0 (33 rules), ships SHA-pinned GitHub Action, Linux `x86_64`+`arm64` binaries, Homebrew formula, and a reproducible **0-import `wasm32`** 8-tab offline workbench ([live demo](https://h4-labs.github.io/blood-sbom/), `94/100 A` Clear in `blood-scanner 0.16.1`). |
| [`agentir`](https://github.com/h4-labs/agentir) | `v0.10.1` | Offline credential-leak scanner (`leakcheck`, 19/19 AI coding agents, 238 rules incl. `xai_api_key`, `531.28 MB/s`), URL userinfo/query/fragment secret redaction, pure-Go SQLite3/WAL/freelist/journal carver, workspace AI rules backdoor scanner (`AGENTIR-RULES-BACKDOOR-001`), emoji-safe Unicode tag decoder (`4,642 MB/s`), and deep `agenttap` wire-violation reconciliation (zero raw secrets printed). |
| [`agenttap`](https://github.com/h4-labs/agenttap) | `v0.11.0` | Offline MCP config / `SKILL.md` scanner (incl. Copilot CLI, Zed, Cline, Roo Code) and local `stdio`/HTTP guard proxy (schema pinning, read-only SQL/CLI/roots/SSRF guards with scrubbed `target_uri`, RGI-safe zero-alloc ASCII Unicode Tag/Bidi sanitizer, `DLP-URI-CRED-001`, `DLP-URI-QUERY-001` query+fragment redaction, `DLP-AI-001` / `DLP-SAAS-001` modern AI/SaaS/age tokens, OCSF 1.3 + 21 Sigma v2 rules). |
| [`casegraph`](https://github.com/h4-labs/casegraph) | `v0.15.0` | Maintenance mode — local SQLite WAL correlation workbench unifying 24 DFIR/AppSec/cloud/K8s/AI-agent formats (`CORR-001..021`, 15 skills, 10 exports; [static demo](https://h4-labs.github.io/casegraph/workbench/)). |
| [`asar-census`](https://github.com/h4-labs/asar-census) | `v0.4.0` | Maintenance mode — offline Electron fuse v1, Mach-O `LC_CODE_SIGNATURE`/entitlements/Helper `.app` signing (`SIGN-MAC-004`), and Windows PE Authenticode auditor ([interactive 133-build scorecard + 44-app 3-OS parity](https://h4-labs.github.io/asar-census/): `1/44` pass all 3-OS checks). |
| [`mcp-diff`](https://github.com/h4-labs/mcp-diff) | `v0.5.0` | Maintenance mode — offline MCP config/snapshot auditor and drift detector + [interactive MCP Registry 3-point census](https://h4-labs.github.io/mcp-diff/) (`103,983 -> 105,145 -> 105,422` servers over 31.3h; `1.02%` OCI digest-pinned). |
| [`mcpguard`](https://github.com/h4-labs/mcpguard) | `v0.6.0` | Maintenance mode — companion Go + TypeScript MCP static scanner (`MCPG-001..008`) and runtime middleware. |

## Install

```bash
# Homebrew (macOS builds from source; Linux x86_64 uses prebuilt release binary)
brew tap h4-labs/tap
brew install agentir agenttap asar-census mcp-diff casegraph mcpguard bundletrace

# Scoop (Windows)
scoop bucket add h4-labs https://github.com/h4-labs/scoop-bucket
scoop install h4-labs/bundletrace h4-labs/agentir h4-labs/agenttap h4-labs/asar-census h4-labs/mcp-diff h4-labs/casegraph h4-labs/mcpguard

# Verify SLSA build provenance on any downloaded release binary
gh attestation verify <binary> --owner h4-labs
```

## Selected Upstream Contributions

Merged PRs across DFIR and security projects (full history on [@h4sec](https://github.com/h4sec)):

- [`Velocidex/velociraptor#5284`](https://github.com/Velocidex/velociraptor/pull/5284) (`#5232`, `#5318`, `#5340`) — Cross-platform `Generic.Applications.AICodingAgents` artifact, MCP hardening, bounds, and unzip FD-leak fixes (`4/4` merged).
- [`Velocidex/SQLiteHunter#61`](https://github.com/Velocidex/SQLiteHunter/pull/61) (`#62`–`#68`) — Cursor IDE Agent Sessions, Chromium SQLite definitions (incl. `visit_source` codes `6`/`7`), zip close checks, and definition FD-leak fixes (`8/8` merged).
- [`Velocidex/evtx#48`](https://github.com/Velocidex/evtx/pull/48) (`#49`–`#53`), [`go-ntfs#116`](https://github.com/Velocidex/go-ntfs/pull/116) (`#117`, `#119`–`#121`), [`go-ese#31`](https://github.com/Velocidex/go-ese/pull/31) (`#32`–`#35`), [`vfilter#151`](https://github.com/Velocidex/vfilter/pull/151)–[`#152`](https://github.com/Velocidex/vfilter/pull/152), [`go-ewf#5`](https://github.com/Velocidex/go-ewf/pull/5), [`go-vmdk#5`](https://github.com/Velocidex/go-vmdk/pull/5) (`#7`, `#9`), [`ordereddict#29`](https://github.com/Velocidex/ordereddict/pull/29)–[`#30`](https://github.com/Velocidex/ordereddict/pull/30), [`go-pe#46`](https://github.com/Velocidex/go-pe/pull/46)–[`#48`](https://github.com/Velocidex/go-pe/pull/48), [`go-journalctl#14`](https://github.com/Velocidex/go-journalctl/pull/14)–[`#15`](https://github.com/Velocidex/go-journalctl/pull/15) & [`cloudvelo#204`](https://github.com/Velocidex/cloudvelo/pull/204) — Parser bounds, offset/regex validation, allocation safety, FD/context leak, export/JSON, sparse/flag, float64 division, CopyRange error, LRU cache, and message-expansion fixes (`42` merged across `Velocidex/*`).
- [`EricZimmerman/KapeFiles#1145`](https://github.com/EricZimmerman/KapeFiles/pull/1145) (`#1148`–`#1152`, `6/6` merged), [`EricZimmerman/SQLECmd#125`](https://github.com/EricZimmerman/SQLECmd/pull/125) & [`tclahr/uac#486`](https://github.com/tclahr/uac/pull/486) — `AICodingAgents` targets (Aider, Windsurf, Zed, Amp, Kiro, Goose, Continue, OpenClaw, Amazon Q, Trae), Cursor IDE Agent Sessions SQLMap, and UAC AI agent artifacts.
- [`ForensicArtifacts/artifacts#697`](https://github.com/ForensicArtifacts/artifacts/pull/697)–[`#699`](https://github.com/ForensicArtifacts/artifacts/pull/699) — AI coding agent forensic artifact definitions (`3/3` merged).
- [`Yamato-Security/hayabusa#1996`](https://github.com/Yamato-Security/hayabusa/pull/1996), [`#1997`](https://github.com/Yamato-Security/hayabusa/pull/1997), [`#2016`](https://github.com/Yamato-Security/hayabusa/pull/2016), [`#2017`](https://github.com/Yamato-Security/hayabusa/pull/2017), [`#2018`](https://github.com/Yamato-Security/hayabusa/pull/2018) & [`hayabusa-evtx#110`](https://github.com/Yamato-Security/hayabusa-evtx/pull/110)–[`#111`](https://github.com/Yamato-Security/hayabusa-evtx/pull/111) — Zero-clone record matching, compiled Channel/EventID gating, base64offset, Unicode case-folding, cyclic cache offset loop, and nested BinXML depth-bound fixes (Rust, `7/7` merged).
- [`fatedier/frp#5753`](https://github.com/fatedier/frp/pull/5753) — Preserved pipelined bytes after HTTP `CONNECT` and switched tcpmux auth comparison to constant-time (merged).
- [`getsops/sops#2450`](https://github.com/getsops/sops/pull/2450), [`#2465`](https://github.com/getsops/sops/pull/2465), [`#2469`](https://github.com/getsops/sops/pull/2469) & [`#2470`](https://github.com/getsops/sops/pull/2470) (`4/4` merged), [`dexidp/dex#5303`](https://github.com/dexidp/dex/pull/5303) (`#5351`, `#5357`, `#5368`, `4/4` merged), [`authelia/authelia#14267`](https://github.com/authelia/authelia/pull/14267), [`go-jose/go-jose#362`](https://github.com/go-jose/go-jose/pull/362), [`zmap/zcrypto#563`](https://github.com/zmap/zcrypto/pull/563), [`open-policy-agent/opa#9822`](https://github.com/open-policy-agent/opa/pull/9822), [`caddyserver/certmagic#458`](https://github.com/caddyserver/certmagic/pull/458), [`cedar-policy/cedar-go#224`](https://github.com/cedar-policy/cedar-go/pull/224), [`MISP/misp-objects#633`](https://github.com/MISP/misp-objects/pull/633) — Security, constant-time MAC, `0600` temp file, crypto/nonce, resource-leak, forwarded-IP parsing, dotenv validation, and schema fixes (merged).
- [`projectdiscovery/*`](https://github.com/search?q=is%3Apr+author%3Ah4sec+org%3Aprojectdiscovery+is%3Amerged&type=pullrequests) — 39 merged Go fixes across `katana`, `subfinder`, `nuclei`, `httpx`, `naabu`, `interactsh`, `uncover`, `proxify`, `dnsx`, `vulnx`, `tlsx`, `cloudlist`, `chaos-client`, `rawhttp`, `fastdialer`, `mapcidr`, `urlfinder`, `utils`, `retryabledns`, `asnmap`, `dsl`, `shuffledns`, `alterx`.

## Status & Limitations

All `h4-labs` tools are pre-1.0 (`v0.x`) and tested against synthetic fixtures plus the cited public datasets (`EVTX-ATTACK-SAMPLES`, public OSS Electron release archives, and the official MCP Registry API). See each repository's `README.md` and `SECURITY.md` for scope limits before production deployment.

## Security Reporting

Report vulnerabilities privately via GitHub Private Vulnerability Reporting on the affected repository.

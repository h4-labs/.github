# h4-labs

Defensive security, runtime telemetry, and DFIR engineering maintained by [@h4sec](https://github.com/h4sec).

## Public Projects

| Repository | Version | Scope |
|---|---|---|
| [`mcpguard`](https://github.com/h4-labs/mcpguard) | `v0.4.1` | Zero-dependency MCP security scanner (CLI, SARIF 2.1.0, GitHub Action; legacy IPv4 SSRF blocking, Claude/Cursor/OpenCode/Kiro/Trae/AmazonQ discovery) and runtime middleware (Go + TypeScript). |
| [`agenttap`](https://github.com/h4-labs/agenttap) | `v0.7.3` | Offline single-binary Go scanner and inline runtime security proxy for MCP servers. Auto-discovers Claude/Cursor/VS Code/Codex/Windsurf/OpenCode/Kiro/Trae/AmazonQ configs and `SKILL.md` files, hardens JSON-RPC framing, blocks rug-pulls/injection/toxic flows, and emits hash-chained OCSF 1.3 + Sigma v2 telemetry. |
| [`agentir`](https://github.com/h4-labs/agentir) | `v0.6.1` | Offline pure-Go (`CGO_ENABLED=0`) DFIR collector and bounded SQLite3/WAL/freelist/rollback-journal carver for 18 AI coding agent ecosystems (incl. Amazon Q Developer & Trae), with deterministic secret redaction, 8-scenario survival benchmark, OCSF correlation, and zero-CDN HTML dossiers. |
| [`asar-census`](https://github.com/h4-labs/asar-census) | `v0.2.0` | Pure-Go (`CGO_ENABLED=0`), zero-dependency Electron fuse wire & `app.asar` security auditor (`FUSE-001..007`, `ASAR-001..010`, `CVE-2026-70597` check, macOS `Info.plist` integrity check, fleet census, SARIF 2.1.0). |
| [`mcp-diff`](https://github.com/h4-labs/mcp-diff) | `v0.2.0` | Zero-dependency pure-Go (`CGO_ENABLED=0`) snapshot & rug-pull drift auditor for MCP Registry manifests, local client configs, and `tools/list` schemas (`MCP-DIFF-001..009`, canonical SHA-256 hashing, SARIF 2.1.0). |
| [`sigma-detection-lab`](https://github.com/h4-labs/sigma-detection-lab) | archived | Windows Sigma v2 detection rules compiled to Microsoft Sentinel KQL and tested against EVTX-ATTACK-SAMPLES captures. |

### Quick Install

```bash
# Homebrew (macOS / Linux)
brew tap h4-labs/tap
brew install agenttap agentir mcpguard asar-census mcp-diff

# Scoop (Windows)
scoop bucket add h4-labs https://github.com/h4-labs/scoop-bucket
scoop install h4-labs/agenttap h4-labs/agentir h4-labs/mcpguard h4-labs/asar-census h4-labs/mcp-diff

# Go
go install github.com/h4-labs/agenttap/cmd/agenttap@v0.7.3
go install github.com/h4-labs/agentir/cmd/agentir@v0.6.1
go install github.com/h4-labs/mcpguard/cmd/mcpguard@v0.4.1
go install github.com/h4-labs/asar-census/cmd/asar-census@v0.2.0
go install github.com/h4-labs/mcp-diff/cmd/mcp-diff@v0.2.0
```

## Merged Upstream Contributions

- [`Velocidex/velociraptor#5232`](https://github.com/Velocidex/velociraptor/pull/5232) — MCP error propagation, `uint64` precision, and form elicitation validation (Go).
- [`Yamato-Security/hayabusa#1997`](https://github.com/Yamato-Security/hayabusa/pull/1997) — Gate detection rules on compiled Channel/EventID AST constraints (Rust).
- [`Yamato-Security/hayabusa#1996`](https://github.com/Yamato-Security/hayabusa/pull/1996) — Avoid cloning parsed EVTX and JSON records before detection (Rust).
- [`Velocidex/SQLiteHunter#61`](https://github.com/Velocidex/SQLiteHunter/pull/61) — Cursor IDE Agent Sessions SQLite rule and synthetic fixture.
- [`EricZimmerman/KapeFiles#1145`](https://github.com/EricZimmerman/KapeFiles/pull/1145) — `Aider.tkape` collection target and `AICodingAgents.tkape` integration.
- [`EricZimmerman/KapeFiles#1148`](https://github.com/EricZimmerman/KapeFiles/pull/1148) — `Windsurf.tkape` collection target and `AICodingAgents.tkape` integration (`v1.2`).
- [`EricZimmerman/KapeFiles#1149`](https://github.com/EricZimmerman/KapeFiles/pull/1149) — `Zed.tkape` collection target and `AICodingAgents.tkape` integration (`v1.3`).
- [`EricZimmerman/KapeFiles#1150`](https://github.com/EricZimmerman/KapeFiles/pull/1150) — `Amp.tkape` and `Kiro.tkape` collection targets and `AICodingAgents.tkape` integration (`v1.4`).
- [`ForensicArtifacts/artifacts#697`](https://github.com/ForensicArtifacts/artifacts/pull/697) — AI coding agent artifact definitions across Windows, macOS, and Linux (`ai_coding_agents.yaml`).
- [`ForensicArtifacts/artifacts#698`](https://github.com/ForensicArtifacts/artifacts/pull/698) — Add `ContinueData`, `GooseData`, `OpenClawData`, and `OpenCodeData` artifact definitions.
- [`EricZimmerman/KapeFiles#1151`](https://github.com/EricZimmerman/KapeFiles/pull/1151) — `Goose.tkape`, `Continue.tkape`, and `OpenClaw.tkape` targets and `AICodingAgents.tkape` integration (`v1.5`).
- [`open-policy-agent/opa#9822`](https://github.com/open-policy-agent/opa/pull/9822) — Include algorithm constraint in `io_jwt` inter-query cache key (`#9819`, Go).
- [`Velocidex/SQLiteHunter#62`](https://github.com/Velocidex/SQLiteHunter/pull/62) — Add Chromium Browser Autofill Addresses rule for modern `Web Data` schema (`#52`).
- [`Velocidex/SQLiteHunter#63`](https://github.com/Velocidex/SQLiteHunter/pull/63) — Add Chromium Browser Login Data metadata rule (omits encrypted password blobs, `#5`).
- [`Velocidex/velociraptor#5284`](https://github.com/Velocidex/velociraptor/pull/5284) — Add cross-platform `Generic.Applications.AICodingAgents` artifact (`MCPServers` with redacted secret values + `Artifacts` inventory and golden test).
- [`Velocidex/SQLiteHunter#64`](https://github.com/Velocidex/SQLiteHunter/pull/64) — Add Chromium Browser Visit Source rule (`visits` + `urls` + `visit_source`) and synthetic fixture (`#21`).
- [`EricZimmerman/KapeFiles#1152`](https://github.com/EricZimmerman/KapeFiles/pull/1152) — Add `AmazonQ.tkape` and `Trae.tkape` targets and integrate into `AICodingAgents.tkape` (`v1.6`, 6/6 merged in `KapeFiles`).

## Open Upstream Security PRs

- [`cilium/tetragon#6317`](https://github.com/cilium/tetragon/pull/6317) — Ignore zero-address undefined weak module symbols on Canonical Livepatch hosts (`#6296`).
- [`projectdiscovery/httpx#2934`](https://github.com/projectdiscovery/httpx/pull/2934) — Route `-unsafe` requests through configured proxy and return `ErrPinnedThroughProxy` for pinned hosts (`#2929`).
- [`tclahr/uac#486`](https://github.com/tclahr/uac/pull/486) — Add `aider.yaml`, `windsurf.yaml`, and `zed.yaml` AI coding agent artifacts (Linux and macOS).
- [`EricZimmerman/SQLECmd#125`](https://github.com/EricZimmerman/SQLECmd/pull/125) — Add Cursor IDE Agent Sessions SQLMap (`state.vscdb`, `cursorDiskKV`).
- [`RyanDFIR/hindsight#516`](https://github.com/RyanDFIR/hindsight/pull/516) — Apply temp copy and `--no_copy` to Firefox non-SQLite files (`#438`).
- [`MISP/misp-objects#633`](https://github.com/MISP/misp-objects/pull/633) — Add `mcp-server` object template (`objects/mcp-server/definition.json`).
- [`ForensicArtifacts/artifacts#699`](https://github.com/ForensicArtifacts/artifacts/pull/699) — Add `ClineData`, `GeminiCLIData`, `GitHubCopilotData`, and `RooCodeData` definitions (16 total harnesses).
- [`fox-it/dissect.target#2028`](https://github.com/fox-it/dissect.target/pull/2028) — Add Claude Code CLI forensic artifacts plugin (`history.jsonl`, redacted `mcpServers`, and permission rules).
- [`fox-it/dissect.regf#48`](https://github.com/fox-it/dissect.regf/pull/48) — Fix inverted `RegistryHive.dirty` header checksum check (`#46`).
- [`fox-it/dissect.regf#49`](https://github.com/fox-it/dissect.regf/pull/49) — Fix subkey lookup casing (`IndexLeaf`), `hashname()` per-character uppercasing (`'ß'`), and stale-hint fallback (`#42`).
- [`fox-it/dissect.target#2033`](https://github.com/fox-it/dissect.target/pull/2033) — Format registry key message in `UnsupportedPluginError` in `MSOffice` and `LSAPlugin` (`#2030`).
- [`anchore/stereoscope#807`](https://github.com/anchore/stereoscope/pull/807) — Memoize and prune backward-link fan-out on indexed globs (`#774`; `6.01s / 4.47 GB` → `3.09ms / 3.42 MB`).
- [`chainguard-dev/malcontent#1881`](https://github.com/chainguard-dev/malcontent/pull/1881) — Add Azure, Oracle Cloud, Alibaba Cloud, and DigitalOcean `discover/cloud` metadata YARA rules (`#1813`).
- [`SigmaHQ/sigma#6824`](https://github.com/SigmaHQ/sigma/pull/6824) — Add Windows and Linux `ELECTRON_RUN_AS_NODE` abuse detection rules.
- [`WithSecureOpenSource/chainsaw#253`](https://github.com/WithSecureOpenSource/chainsaw/pull/253) — Interpret `--from`/`--to` in local timezone when `--local` is set in `search` and `hunt`.
- [`decalage2/oletools#903`](https://github.com/decalage2/oletools/pull/903) — Eliminate quadratic ReDoS in `msodde` CSV/XML DDE matching (`#875`).
- [`aquasecurity/trivy-checks#710`](https://github.com/aquasecurity/trivy-checks/pull/710) — Preserve `ARG` values containing `=` in `DS-0031` (`split_args`, 75/75 OPA tests).
- [`aquasecurity/trivy-checks#711`](https://github.com/aquasecurity/trivy-checks/pull/711) — Check all colon-separated segments instead of indexing with line number in `KSV-01010` (59/59 OPA tests).
- [`SigmaHQ/sigma#6825`](https://github.com/SigmaHQ/sigma/pull/6825) — Add Windows and Linux Git config command execution persistence rules.
- [`ossf/scorecard#5581`](https://github.com/ossf/scorecard/pull/5581) — Detect `toJSON()` of untrusted `github.event.*` parent objects in `Dangerous-Workflow`.
- [`SigmaHQ/sigma#6826`](https://github.com/SigmaHQ/sigma/pull/6826) — Add Windows and Linux `NODE_OPTIONS` module preloading detection rules.
- [`falcosecurity/rules#414`](https://github.com/falcosecurity/rules/pull/414) — Expand `Contact cloud metadata service from container` to cover ECS, Alibaba Cloud, and IPv6 IMDS endpoints.
- [`sigstore/rekor#3138`](https://github.com/sigstore/rekor/pull/3138) — Fix `SignedNote.Verify` to accept any valid matching signature on multi-signed notes/checkpoints.
- [`cloudflare/cfssl#1481`](https://github.com/cloudflare/cfssl/pull/1481) — Fix nil `*net.IPNet` entries, short-slice panics, and non-canonical IPv6 keys in `whitelist` `UnmarshalJSON`.
- [`corazawaf/coraza#1935`](https://github.com/corazawaf/coraza/pull/1935) — Fix two `t:normalisePathWin` traversal bypasses (dot-space trimming and re-normalization after ADS stripping).
- [`golang-jwt/jwt#585`](https://github.com/golang-jwt/jwt/pull/585) — Restore constant-time comparison in `Validator.verifyAudience` (`#550`).
- [`in-toto/attestation#645`](https://github.com/in-toto/attestation/pull/645) — Fix `TypeError` in Python SCAI `AttributeReport.copy_from_pb` (`#615`).
- [`open-policy-agent/opa-envoy-plugin#930`](https://github.com/open-policy-agent/opa-envoy-plugin/pull/930) — Add gRPC unary/stream panic recovery interceptors (`#925`).
- [`secure-systems-lab/go-securesystemslib#183`](https://github.com/secure-systems-lab/go-securesystemslib/pull/183) — Fix slice-aliasing bug skipping providers after duplicate-`keyID` removal in `dsse.VerifyAndDecode`.

## Security Reporting

To report a vulnerability in any `h4-labs` repository, use GitHub Private Vulnerability Reporting on the affected repository.

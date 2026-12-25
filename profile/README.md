# h4-labs

Open-source defensive security and DFIR tools maintained by [@h4sec](https://github.com/h4sec).

## Active Tools & Research

| Repository | Release | What It Does |
|---|---|---|
| [`agentir`](https://github.com/h4-labs/agentir) | `v0.9.0` | Offline credential-leak scanner (`leakcheck --repo .` / fail-closed `--format attest`) and pure-Go SQLite3/WAL/freelist/journal carver covering 17 AI coding agent collector groups (19 agent names; zero raw secrets printed). |
| [`agenttap`](https://github.com/h4-labs/agenttap) | `v0.8.0` | Offline MCP config / `SKILL.md` scanner and local `stdio`/HTTP guard proxy (schema pinning, read-only SQL/CLI/roots guards, OCSF 1.3 + Sigma v2). |
| [`casegraph`](https://github.com/h4-labs/casegraph) | `v0.9.0` | Local SQLite WAL correlation workbench unifying 19 DFIR/AppSec/cloud formats ([static demo](https://h4-labs.github.io/casegraph/workbench/)). |
| [`asar-census`](https://github.com/h4-labs/asar-census) | `v0.3.0` | Offline Electron fuse wire and `app.asar` auditor + SVG `badge` + `--format fix` ([interactive 110-app scorecard](https://h4-labs.github.io/asar-census/): `81/110` keep `RunAsNode` on, `12/110` hardened; patched-only `n=73`: `11/73`). |
| [`mcp-diff`](https://github.com/h4-labs/mcp-diff) | `v0.4.0` | Offline MCP config/snapshot auditor (`audit`) and drift detector (`diff`) + [interactive MCP Registry census](https://h4-labs.github.io/mcp-diff/) (`103,983 → 105,145` servers over 25h; `31/3,014` [`1.03%`] OCI refs pinned). |
| [`mcpguard`](https://github.com/h4-labs/mcpguard) | `v0.5.0` | Companion Go + TypeScript MCP static scanner and runtime middleware. |

## Install

```bash
# Homebrew (macOS / Linux)
brew tap h4-labs/tap
brew install agentir agenttap asar-census mcp-diff casegraph

# Scoop (Windows)
scoop bucket add h4-labs https://github.com/h4-labs/scoop-bucket
scoop install h4-labs/agentir h4-labs/agenttap h4-labs/asar-census h4-labs/mcp-diff h4-labs/casegraph

# Verify SLSA build provenance on any downloaded release binary
gh attestation verify <binary> --owner h4-labs
```

## Selected Upstream Contributions

Merged PRs across DFIR and security projects (full history on [@h4sec](https://github.com/h4sec)):

- [`Velocidex/velociraptor#5284`](https://github.com/Velocidex/velociraptor/pull/5284) — Cross-platform `Generic.Applications.AICodingAgents` artifact and golden test (merged).
- [`Velocidex/velociraptor#5232`](https://github.com/Velocidex/velociraptor/pull/5232) — MCP error propagation, `uint64` precision in `run_vql`, and elicitation validation (merged).
- [`Velocidex/SQLiteHunter#61`](https://github.com/Velocidex/SQLiteHunter/pull/61) (`#62`–`#64`) — Cursor IDE Agent Sessions and Chromium SQLite definitions (4/4 merged).
- [`Velocidex/evtx#48`](https://github.com/Velocidex/evtx/pull/48) & [`go-ntfs#116`](https://github.com/Velocidex/go-ntfs/pull/116) — Parser bounds and Huffman allocation guards (merged).
- [`EricZimmerman/KapeFiles#1145`](https://github.com/EricZimmerman/KapeFiles/pull/1145) (`#1148`–`#1152`) — `AICodingAgents` targets: Aider, Windsurf, Zed, Amp, Kiro, Goose, Continue, OpenClaw, Amazon Q, Trae (6/6 merged).
- [`ForensicArtifacts/artifacts#697`](https://github.com/ForensicArtifacts/artifacts/pull/697)–[`#699`](https://github.com/ForensicArtifacts/artifacts/pull/699) — AI coding agent forensic artifact definitions (3/3 merged).
- [`Yamato-Security/hayabusa#1996`](https://github.com/Yamato-Security/hayabusa/pull/1996) & [`#1997`](https://github.com/Yamato-Security/hayabusa/pull/1997) — Zero-clone record matching and compiled Channel/EventID gating (Rust, merged).
- [`open-policy-agent/opa#9822`](https://github.com/open-policy-agent/opa/pull/9822) — Include algorithm in `io_jwt` inter-query cache key (merged).
- [`caddyserver/certmagic#458`](https://github.com/caddyserver/certmagic/pull/458), [`dexidp/dex#5303`](https://github.com/dexidp/dex/pull/5303), [`cedar-policy/cedar-go#224`](https://github.com/cedar-policy/cedar-go/pull/224), [`MISP/misp-objects#633`](https://github.com/MISP/misp-objects/pull/633) — Security and schema fixes (merged).
- [`projectdiscovery/*`](https://github.com/search?q=is%3Apr+author%3Ah4sec+org%3Aprojectdiscovery+is%3Amerged&type=pullrequests) — 13 merged Go fixes across `nuclei`, `httpx`, `tlsx`, `naabu`, `rawhttp`, `mapcidr`, `urlfinder`, `utils`, `retryabledns`, `vulnx`, `asnmap`, `dsl`, `fastdialer`.

## Status & Limitations

All `h4-labs` tools are pre-1.0 (`v0.x`) and tested against synthetic fixtures plus the cited public datasets (`EVTX-ATTACK-SAMPLES`, public OSS Electron release archives, and the official MCP Registry API). See each repository's `README.md` and `SECURITY.md` for scope limits before production deployment.

## Security Reporting

Report vulnerabilities privately via GitHub Private Vulnerability Reporting on the affected repository.

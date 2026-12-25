# h4-labs

Open-source defensive security and DFIR tools maintained by [@h4sec](https://github.com/h4sec).

## Flagship Tools

| Repository | Release | What It Does |
|---|---|---|
| [`agentir`](https://github.com/h4-labs/agentir) | `main` (`v0.8.1`+) | Find deleted API keys still surviving inside Cursor, Claude Code, Codex, and other AI coding agents' SQLite/WAL history (`leakcheck --repo .` / fail-closed `--format attest`, zero raw secrets printed; `18 ms`, `0` non-self-referential FPs across `264` non-test source files / `1.97 MB` from our own 6 repos). |
| [`asar-census`](https://github.com/h4-labs/asar-census) | `main` (`v0.2.4`+) | Offline Electron fuse wire and `app.asar` auditor + SVG `badge` + `--format fix` ([interactive 67-app scorecard](https://h4-labs.github.io/asar-census/): `47/67` keep `RunAsNode` on, `45/67` keep `NODE_OPTIONS` on, `6/67` hardened; patched-only `n=46`: `6/46`). |
| [`mcp-diff`](https://github.com/h4-labs/mcp-diff) | `main` (`v0.3.1`+) | Offline MCP config/snapshot auditor (`audit`) and drift detector (`diff`) + [interactive 103,983-server MCP Registry census](https://h4-labs.github.io/mcp-diff/) (`29/2,990` [`0.97%`] OCI refs pinned; `29/1,943` [`1.49%`] excl. top bulk publisher). |

## Other Tools & Research

| Repository | Release | Scope |
|---|---|---|
| [`casegraph`](https://github.com/h4-labs/casegraph) | `v0.8.4` | Local SQLite WAL correlation workbench unifying 19 DFIR/AppSec/cloud formats ([static demo](https://h4-labs.github.io/casegraph/workbench/)). |
| [`agenttap`](https://github.com/h4-labs/agenttap) | `v0.7.5` | Offline MCP config / `SKILL.md` scanner and local `stdio`/HTTP guard proxy (OCSF 1.3 + Sigma v2). |
| [`mcpguard`](https://github.com/h4-labs/mcpguard) | `v0.4.2` | Companion Go + TypeScript MCP static scanner and runtime middleware. |

## Install

```bash
# Homebrew (macOS / Linux)
brew tap h4-labs/tap
brew install agentir asar-census

# Scoop (Windows)
scoop bucket add h4-labs https://github.com/h4-labs/scoop-bucket
scoop install h4-labs/agentir h4-labs/asar-census
```

## Selected Upstream Contributions

Highlights from repeat contributions across DFIR and security projects (full history on [@h4sec](https://github.com/h4sec)):

- [`Velocidex/velociraptor#5284`](https://github.com/Velocidex/velociraptor/pull/5284) — Cross-platform `Generic.Applications.AICodingAgents` artifact and golden test (merged).
- [`Velocidex/velociraptor#5232`](https://github.com/Velocidex/velociraptor/pull/5232) — MCP error propagation, `uint64` precision in `run_vql`, and elicitation validation (merged).
- [`Velocidex/SQLiteHunter#61`](https://github.com/Velocidex/SQLiteHunter/pull/61) (`#62`–`#64`) — Cursor IDE Agent Sessions and Chromium SQLite definitions (4/4 merged).
- [`Velocidex/evtx#48`](https://github.com/Velocidex/evtx/pull/48) & [`go-ntfs#116`](https://github.com/Velocidex/go-ntfs/pull/116) — Parser bounds and Huffman allocation guards (merged).
- [`EricZimmerman/KapeFiles#1145`](https://github.com/EricZimmerman/KapeFiles/pull/1145) (`#1148`–`#1152`) — `AICodingAgents` targets: Aider, Windsurf, Zed, Amp, Kiro, Goose, Continue, OpenClaw, Amazon Q, Trae (6/6 merged).
- [`ForensicArtifacts/artifacts#697`](https://github.com/ForensicArtifacts/artifacts/pull/697)–[`#699`](https://github.com/ForensicArtifacts/artifacts/pull/699) — AI coding agent forensic artifact definitions (3/3 merged).
- [`Yamato-Security/hayabusa#1996`](https://github.com/Yamato-Security/hayabusa/pull/1996) & [`#1997`](https://github.com/Yamato-Security/hayabusa/pull/1997) — Zero-clone record matching and compiled Channel/EventID gating (Rust, merged).
- [`open-policy-agent/opa#9822`](https://github.com/open-policy-agent/opa/pull/9822) — Include algorithm in `io_jwt` inter-query cache key (merged).
- [`caddyserver/certmagic#458`](https://github.com/caddyserver/certmagic/pull/458), [`dexidp/dex#5303`](https://github.com/dexidp/dex/pull/5303), [`cedar-policy/cedar-go#224`](https://github.com/cedar-policy/cedar-go/pull/224), [`MISP/misp-objects#633`](https://github.com/MISP/misp-objects/pull/633) — Security and schema fixes (merged).
- [`projectdiscovery/*`](https://github.com/pulls?q=is%3Apr+author%3Ah4sec+org%3Aprojectdiscovery+is%3Amerged) — 13 merged Go fixes across `nuclei`, `httpx`, `tlsx`, `naabu`, `rawhttp`, `mapcidr`, `urlfinder`, `utils`, `retryabledns`, `vulnx`, `asnmap`, `dsl`, `fastdialer`.
- [`BaaRai/ARTEX#2029`](https://github.com/BaaRai/ARTEX/pull/2029) — Offline `electron-fuses` hardening checker skill with discovery-cap reporting (merged).

## Security Reporting

Report vulnerabilities privately via GitHub Private Vulnerability Reporting on the affected repository.

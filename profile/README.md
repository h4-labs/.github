# h4-labs

Defensive security, runtime telemetry, and DFIR engineering maintained by [@h4sec](https://github.com/h4sec).

## Public Projects

- **[agentir](https://github.com/h4-labs/agentir)** (`v0.4.0`) — Offline pure-Go (`CGO_ENABLED=0`) DFIR collector and SQLite3/WAL/freelist/rollback-journal carver for 10 AI coding agent ecosystems, with deterministic secret redaction, OCSF correlation, and zero-CDN HTML dossiers.
- **[agenttap](https://github.com/h4-labs/agenttap)** (`v0.7.0`) — Offline single-binary Go scanner and inline runtime security proxy for MCP servers. Audits local IDE/CLI configs & `SKILL.md` files, blocks rug-pulls, CLI flag/SQL injection, and toxic tool flows in `<0.1 ms`, and emits hash-chained OCSF 1.3 + Sigma v2 telemetry.
- **[sigma-detection-lab](https://github.com/h4-labs/sigma-detection-lab)** — Tuned Windows Sigma v2 rules compiled to Microsoft Sentinel KQL and verified against 1,010 real `.evtx` attack and noise events (`0` background false positives).

## Upstream Security & DFIR Contributions

- Merged: [`Yamato-Security/hayabusa#1996`](https://github.com/Yamato-Security/hayabusa/pull/1996) — Avoid cloning EVTX/JSON records prior to Sigma rule evaluation (Rust).
- Merged: [`Velocidex/velociraptor#5232`](https://github.com/Velocidex/velociraptor/pull/5232) — MCP error propagation, `uint64` precision, and form elicitation validation (Go).
- Merged: [`EricZimmerman/KapeFiles#1145`](https://github.com/EricZimmerman/KapeFiles/pull/1145) — `Aider.tkape` forensic collection target and `AICodingAgents.tkape` integration.
- Open PR: [`Velocidex/SQLiteHunter#61`](https://github.com/Velocidex/SQLiteHunter/pull/61) — Cursor IDE Agent Sessions SQLite rule and synthetic fixture.

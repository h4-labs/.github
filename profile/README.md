# h4-labs

Defensive security, runtime telemetry, and DFIR engineering maintained by [@h4sec](https://github.com/h4sec).

## Public Projects

- **[agenttap](https://github.com/h4-labs/agenttap)** (`v0.7.0`) — Offline single-binary Go scanner and inline runtime security proxy for MCP servers. Audits local IDE/CLI configs & `SKILL.md` files, blocks rug-pulls, CLI flag/SQL injection, and toxic tool flows in `<0.1 ms`, and emits hash-chained OCSF 1.3 + Sigma v2 telemetry.
- **[sigma-detection-lab](https://github.com/h4-labs/sigma-detection-lab)** — Tuned Windows Sigma v2 rules compiled to Microsoft Sentinel KQL and verified against 1,010 real `.evtx` attack and noise events (`0` background false positives).

## Merged Upstream Security & DFIR Contributions

- [`Yamato-Security/hayabusa#1996`](https://github.com/Yamato-Security/hayabusa/pull/1996) — Avoid cloning EVTX/JSON records prior to Sigma rule evaluation (Rust).
- [`Velocidex/velociraptor#5232`](https://github.com/Velocidex/velociraptor/pull/5232) — MCP error propagation, `uint64` precision, and form elicitation validation (Go).
- [`EricZimmerman/KapeFiles#1145`](https://github.com/EricZimmerman/KapeFiles/pull/1145) — `Aider.tkape` forensic collection target and `AICodingAgents.tkape` integration.

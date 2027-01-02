# h4-labs

Open-source security, reverse engineering, and DFIR tools maintained by [@h4sec](https://github.com/h4sec).

Every tool runs offline as a single native binary — several also compile to zero-import WebAssembly so you can inspect binaries, PCAPs, EVTX logs, or Blood code right in your browser without uploading a byte.

## Start Here

| Tool | What it does | Try it |
|---|---|---|
| **[`bloodray`](https://github.com/h4-labs/bloodray)** | Fast offline reverse-engineering workbench and structured decompiler in Blood (`ELF`, `PE`, `Mach-O`, `WASM`; `x86-64`, `AArch64`, `RISC-V`, taint analysis). | [Browser Studio](https://h4-labs.github.io/bloodray/) · `brew install h4-labs/tap/bloodray` |
| **[`bloodtrap`](https://github.com/h4-labs/bloodtrap)** | Static bug and trap finder for Blood — catches UTF-8 slice traps, integer overflows, unbounded allocations, HashDoS, and unsafe code before runtime. | [Browser Studio](https://h4-labs.github.io/bloodtrap/) · `brew install h4-labs/tap/bloodtrap` |
| **[`refract`](https://github.com/h4-labs/refract)** | Single-binary HTTP/HTTPS proxy, multi-role RBAC differential tester, and concurrency/race-condition lab in Go. | [Live Demo](https://h4-labs.github.io/refract/) · `go install github.com/h4-labs/refract/cmd/refract@latest` |
| **[`agentir`](https://github.com/h4-labs/agentir)** | Finds deleted API keys surviving in Cursor, Claude Code, Codex, and 16 other AI coding agents' SQLite/WAL history without printing raw secrets. | [Releases](https://github.com/h4-labs/agentir/releases/latest) · `brew install h4-labs/tap/agentir` |

## Pure-Blood DFIR & Supply-Chain Suite

| Tool | Purpose | Studio |
|---|---|---|
| [`blood-evtx`](https://github.com/h4-labs/blood-evtx) | Windows EVTX parser, slack carver, tamper detector, and Sigma v2 engine (`220` files / `53 MB` in `1.34s`). | [Open](https://h4-labs.github.io/blood-evtx/) |
| [`blood-pcap`](https://github.com/h4-labs/blood-pcap) | PCAP/PCAPNG dissector, TLS JA4/JA4S fingerprinter, DNS tunnel detector, and credential-redacting inspector. | [Open](https://h4-labs.github.io/blood-pcap/) |
| [`blood-yara`](https://github.com/h4-labs/blood-yara) | YARA-subset scanner with linear-time regexes and PE/ELF RWX and entropy triage. | [Open](https://h4-labs.github.io/blood-yara/) |
| [`blood-sbom`](https://github.com/h4-labs/blood-sbom) | SBOM, capability/FFI lineage, and native binary auditor for Blood workspaces. | [Open](https://h4-labs.github.io/blood-sbom/) |
| [`blood-hunt`](https://github.com/h4-labs/blood-hunt) | Correlates findings across DFIR, binary, and agent tools into attack graphs in the browser. | [Open](https://h4-labs.github.io/blood-hunt/) |

## Rust & Agent Tooling

- [`bundletrace`](https://github.com/h4-labs/bundletrace) — Offline Electron ASAR, JS bundle, VSIX/CRX, and HAR security analyzer ([demo](https://h4-labs.github.io/bundletrace/)).
- [`bpfguard`](https://github.com/h4-labs/bpfguard) — Static eBPF ELF and BTF capability auditor — no kernel, no root required.
- [`capguard`](https://github.com/h4-labs/capguard) — Audits Rust `build.rs` and `proc-macro` crates for hidden network, exec, and FFI capabilities without executing them.
- [`agenttap`](https://github.com/h4-labs/agenttap) — Local security scanner and runtime firewall proxy for MCP servers.

## Selected Upstream Work

211 merged pull requests across external security, DFIR, identity, and systems repositories (full list on [@h4sec](https://github.com/h4sec)):

- **Blood ecosystem:** [`ilyasakin/bloodpdf`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3Ailyasakin%2Fbloodpdf+is%3Amerged&type=pullrequests) (`23`), [`s-kris/transfuse`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3As-kris%2Ftransfuse+is%3Amerged&type=pullrequests) (`15`), [`Dafenxz0/blooddesk`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3ADafenxz0%2Fblooddesk+is%3Amerged&type=pullrequests) (`5`), [`0xkernveil/BloodDB#22`](https://github.com/0xkernveil/BloodDB/pull/22) (`1`)
- **Security & DFIR:** [`projectdiscovery/*`](https://github.com/search?q=is%3Apr+author%3Ah4sec+org%3Aprojectdiscovery+is%3Amerged&type=pullrequests) (`39`), [`Yamato-Security/hayabusa`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3AYamato-Security%2Fhayabusa+is%3Amerged&type=pullrequests) (`17`) + [`hayabusa-evtx`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3AYamato-Security%2Fhayabusa-evtx+is%3Amerged&type=pullrequests) (`4`), [`BaaRai/ARTEX`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3ABaaRai%2FARTEX+is%3Amerged&type=pullrequests) (`15`), [`EricZimmerman/KapeFiles`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3AEricZimmerman%2FKapeFiles+is%3Amerged&type=pullrequests) (`6`), [`ForensicArtifacts/artifacts`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3AForensicArtifacts%2Fartifacts+is%3Amerged&type=pullrequests) (`3`)
- **Identity, Secrets & Policy:** [`getsops/sops`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3Agetsops%2Fsops+is%3Amerged&type=pullrequests) (`10`), [`dexidp/dex`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3Adexidp%2Fdex+is%3Amerged&type=pullrequests) (`6`), [`cedar-policy/cedar-go`](https://github.com/search?q=is%3Apr+author%3Ah4sec+repo%3Acedar-policy%2Fcedar-go+is%3Amerged&type=pullrequests) (`2`), [`authelia/authelia`](https://github.com/authelia/authelia/pull/14267) (`1`), [`open-policy-agent/opa`](https://github.com/open-policy-agent/opa/pull/9822) (`1`), [`go-jose/go-jose`](https://github.com/go-jose/go-jose/pull/362) (`1`), [`zmap/zcrypto`](https://github.com/zmap/zcrypto/pull/563) (`1`), [`caddyserver/certmagic`](https://github.com/caddyserver/certmagic/pull/458) (`1`)

<details>
<summary>Install & maintenance-mode tools</summary>

```bash
# Homebrew (macOS / Linux)
brew tap h4-labs/tap
brew install bloodray bloodtrap refract agentir agenttap bundletrace bpfguard capguard blood-evtx blood-pcap blood-yara blood-sbom blood-hunt

# Scoop (Windows)
scoop bucket add h4-labs https://github.com/h4-labs/scoop-bucket
scoop install h4-labs/refract h4-labs/bundletrace h4-labs/bpfguard h4-labs/capguard h4-labs/agentir h4-labs/agenttap

# Verify SLSA provenance on any release binary
gh attestation verify <binary> --owner h4-labs
```

**Maintenance mode:** `casegraph`, `asar-census`, `mcp-diff`, `mcpguard`. **Archived:** `sigma-detection-lab`.

</details>

## Security

Report vulnerabilities privately via GitHub Private Vulnerability Reporting on the affected repository. Most tools are pre-1.0 (`v0.x`); see each repository's `README.md` for known scope limits and caveats.

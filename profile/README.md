# h4-labs

Defensive security, runtime telemetry, and DFIR engineering maintained by [@h4sec](https://github.com/h4sec).

## Public Projects

| Repository | Version | Scope |
|---|---|---|
| [`mcpguard`](https://github.com/h4-labs/mcpguard) | `v0.4.2` | Zero-dependency MCP security scanner (CLI, SARIF 2.1.0, GitHub Action; legacy IPv4 + NAT64/reserved SSRF blocking, double-encoded path rejection, Claude/Cursor/OpenCode/Kiro/Trae/AmazonQ discovery) and runtime middleware (Go + TypeScript). |
| [`agenttap`](https://github.com/h4-labs/agenttap) | `v0.7.5` | Offline single-binary Go scanner and inline runtime security proxy for MCP servers. Discovers Claude/Cursor/VS Code/Codex/Windsurf/OpenCode/Kiro/Trae/AmazonQ configs and `SKILL.md` files, hardens JSON-RPC framing, blocks shorthand IPv4/NAT64 SSRF, rug-pulls/injection/toxic flows, and emits canonical 12-hex secret SHA-256 fingerprints (`partialFingerprints.secretSha256Prefix` + OCSF) with hash-chained OCSF 1.3 + Sigma v2 telemetry. |
| [`casegraph`](https://github.com/h4-labs/casegraph) | `v0.8.4` | One-command (`casegraph auto`) alert-collapse, kill-chain timeline, and fleet workbench in pure Go (`CGO_ENABLED=0`, SQLite WAL, zero Docker/CDN). Content-sniffs 19 formats (incl. real `mcp-diff` `afterSource`/`ruleId`), auto-runs 13 offline skills (incl. `opengrep`, `zizmor`, `trivy`, `osv-scanner`, `syft`, `agenttap`, `hayabusa`), scrubs raw credentials uniformly across all text adapters, joins canonical `secret_fp` across `agentir`, `agenttap` (SARIF/OCSF), and `betterleaks`/`gitleaks`, handles `.zip`/`.tar.gz` archives + `stdin`, expiring `.casegraph.yml` waivers, deterministic `--baseline` CI gating, `casegraph fleet` rollups, and `CORR-001..014` (`83` EVTX files in `578 ms`, `98%` collapsed; reproducible 17-input demo `41 -> 3 chains, 92% collapsed`). Exports BloodHound OpenGraph v8, ATT&CK Navigator v4.5, STIX 2.1, Sigma v2, OCSF 1.3, SARIF 2.1.0, and print-ready SVG HTML ([workbench demo](https://h4-labs.github.io/casegraph/workbench/)). |
| [`agentir`](https://github.com/h4-labs/agentir) | `v0.8.1` | Offline pure-Go (`CGO_ENABLED=0`) `leakcheck` credential scanner (**237 rules**, incl. 218 MIT Gitleaks + entropy + `--repo` git-history correlation + `--format sarif` with `secretSha256Prefix`) & SQLite3/WAL/freelist/rollback-journal carver for 18 AI coding agent ecosystems. |
| [`asar-census`](https://github.com/h4-labs/asar-census) | `v0.2.4` | Pure-Go (`CGO_ENABLED=0`), zero-dependency Electron fuse wire & `app.asar` security auditor (Linux/Windows/macOS `Electron Framework`/reverse-DNS/renamed `.bin`), plus [27-app 2026 Electron Fuse Scorecard](https://github.com/h4-labs/asar-census/blob/main/docs/electron-scorecard-2026-12.md) (**27/27 decoded**; 4/27 fully hardened). |
| [`mcp-diff`](https://github.com/h4-labs/mcp-diff) | `v0.3.1` | Zero-dependency pure-Go (`CGO_ENABLED=0`) snapshot & rug-pull drift auditor for MCP Registry manifests, local client configs, and `tools/list` schemas (`MCP-DIFF-001..010`, canonical SHA-256 hashing, default-port scheme downgrade detection, rune-safe truncation, GitHub Action, SARIF 2.1.0), plus [25,000-server MCP Registry census](https://github.com/h4-labs/mcp-diff/blob/main/docs/registry-census-2026-12.md). |
| [`sigma-detection-lab`](https://github.com/h4-labs/sigma-detection-lab) | archived | Windows Sigma v2 detection rules compiled to Microsoft Sentinel KQL and tested against EVTX-ATTACK-SAMPLES captures. |

### Quick Install

```bash
# Homebrew (macOS / Linux)
brew tap h4-labs/tap
brew install casegraph agenttap agentir mcpguard asar-census mcp-diff

# Scoop (Windows)
scoop bucket add h4-labs https://github.com/h4-labs/scoop-bucket
scoop install h4-labs/casegraph h4-labs/agenttap h4-labs/agentir h4-labs/mcpguard h4-labs/asar-census h4-labs/mcp-diff

# Go
go install github.com/h4-labs/casegraph/cmd/casegraph@v0.8.4
go install github.com/h4-labs/agenttap/cmd/agenttap@v0.7.5
go install github.com/h4-labs/agentir/cmd/agentir@v0.8.1
go install github.com/h4-labs/mcpguard/cmd/mcpguard@v0.4.2
go install github.com/h4-labs/asar-census/cmd/asar-census@v0.2.4
go install github.com/h4-labs/mcp-diff/cmd/mcp-diff@v0.3.1
```

## Merged Upstream Contributions (37)

- [`caddyserver/certmagic#458`](https://github.com/caddyserver/certmagic/pull/458) — Strip `..` after `safeKeyRE` in `KeyBuilder.Safe` so removed chars cannot coalesce (Go).
- [`MISP/misp-objects#633`](https://github.com/MISP/misp-objects/pull/633) — Add `mcp-server` object template (`objects/mcp-server/definition.json`).

- [`Velocidex/velociraptor#5232`](https://github.com/Velocidex/velociraptor/pull/5232) — MCP error propagation, `uint64` precision, and form elicitation validation (Go).
- [`Velocidex/velociraptor#5284`](https://github.com/Velocidex/velociraptor/pull/5284) — Add cross-platform `Generic.Applications.AICodingAgents` artifact (`MCPServers` with redacted secret values + `Artifacts` inventory and golden test).
- [`Velocidex/evtx#48`](https://github.com/Velocidex/evtx/pull/48) — Enforce size bounds and end boundary in `ConsumeBytes` and array consumers (Go).
- [`Velocidex/go-ntfs#116`](https://github.com/Velocidex/go-ntfs/pull/116) — Validate `decompressed_size` before allocating output buffer in `XpressHuffmanDecompress` (Go).
- [`Yamato-Security/hayabusa#1996`](https://github.com/Yamato-Security/hayabusa/pull/1996) — Avoid cloning parsed EVTX and JSON records before detection (Rust).
- [`Yamato-Security/hayabusa#1997`](https://github.com/Yamato-Security/hayabusa/pull/1997) — Gate detection rules on compiled Channel/EventID AST constraints (Rust).
- [`open-policy-agent/opa#9822`](https://github.com/open-policy-agent/opa/pull/9822) — Include algorithm constraint in `io_jwt` inter-query cache key (`#9819`, Go).
- [`cedar-policy/cedar-go#224`](https://github.com/cedar-policy/cedar-go/pull/224) — Prevent silent `int64` overflow in `NewDecimal` and `NewDecimalFromFloat` (Go).
- [`dexidp/dex#5303`](https://github.com/dexidp/dex/pull/5303) — Check HTTP status codes and escape `userID` in Keystone connector lookups (Go).
- [`ForensicArtifacts/artifacts#697`](https://github.com/ForensicArtifacts/artifacts/pull/697) — AI coding agent artifact definitions across Windows, macOS, and Linux (`ai_coding_agents.yaml`).
- [`ForensicArtifacts/artifacts#698`](https://github.com/ForensicArtifacts/artifacts/pull/698) — Add `ContinueData`, `GooseData`, `OpenClawData`, and `OpenCodeData` artifact definitions.
- [`ForensicArtifacts/artifacts#699`](https://github.com/ForensicArtifacts/artifacts/pull/699) — Add `ClineData`, `GeminiCLIData`, `GitHubCopilotData`, and `RooCodeData` definitions (3/3 merged).
- [`EricZimmerman/KapeFiles#1145`](https://github.com/EricZimmerman/KapeFiles/pull/1145) — `Aider.tkape` collection target and `AICodingAgents.tkape` integration.
- [`EricZimmerman/KapeFiles#1148`](https://github.com/EricZimmerman/KapeFiles/pull/1148) — `Windsurf.tkape` collection target and `AICodingAgents.tkape` integration (`v1.2`).
- [`EricZimmerman/KapeFiles#1149`](https://github.com/EricZimmerman/KapeFiles/pull/1149) — `Zed.tkape` collection target and `AICodingAgents.tkape` integration (`v1.3`).
- [`EricZimmerman/KapeFiles#1150`](https://github.com/EricZimmerman/KapeFiles/pull/1150) — `Amp.tkape` and `Kiro.tkape` collection targets and `AICodingAgents.tkape` integration (`v1.4`).
- [`EricZimmerman/KapeFiles#1151`](https://github.com/EricZimmerman/KapeFiles/pull/1151) — `Goose.tkape`, `Continue.tkape`, and `OpenClaw.tkape` targets and `AICodingAgents.tkape` integration (`v1.5`).
- [`EricZimmerman/KapeFiles#1152`](https://github.com/EricZimmerman/KapeFiles/pull/1152) — `AmazonQ.tkape` and `Trae.tkape` targets and `AICodingAgents.tkape` integration (`v1.6`, 6/6 merged in `KapeFiles`).
- [`Velocidex/SQLiteHunter#61`](https://github.com/Velocidex/SQLiteHunter/pull/61) — Cursor IDE Agent Sessions SQLite rule and synthetic fixture.
- [`Velocidex/SQLiteHunter#62`](https://github.com/Velocidex/SQLiteHunter/pull/62) — Chromium Browser Autofill Addresses rule for modern `Web Data` schema (`#52`).
- [`Velocidex/SQLiteHunter#63`](https://github.com/Velocidex/SQLiteHunter/pull/63) — Chromium Browser Login Data metadata rule (omits encrypted password blobs, `#5`).
- [`Velocidex/SQLiteHunter#64`](https://github.com/Velocidex/SQLiteHunter/pull/64) — Chromium Browser Visit Source rule (`visits` + `urls` + `visit_source`) and synthetic fixture (`#21`, 4/4 merged).
- [`projectdiscovery/tlsx#1144`](https://github.com/projectdiscovery/tlsx/pull/1144) — Preserve JARM probe slot alignment and use `|||` placeholder on failed probes (Go).
- [`projectdiscovery/mapcidr#969`](https://github.com/projectdiscovery/mapcidr/pull/969) — Normalize IPv4-mapped IPv6 CIDRs in `RemoveCIDRs` and `removeCIDR` (Go).
- [`projectdiscovery/urlfinder#227`](https://github.com/projectdiscovery/urlfinder/pull/227) — Block zoned IPv6 spoofing and custom regex fallthrough in `Manager.validateDNS` (Go).
- [`projectdiscovery/vulnx#557`](https://github.com/projectdiscovery/vulnx/pull/557) — Promote duplicate `under_investigation` VEX statements to `affected` (Go).
- [`projectdiscovery/asnmap#862`](https://github.com/projectdiscovery/asnmap/pull/862) — Skip `null` entries in API JSON response arrays to prevent panic (Go).
- [`projectdiscovery/rawhttp#604`](https://github.com/projectdiscovery/rawhttp/pull/604) — Guard nil pool map, return nil on dial error, and parse portless IPv6 host for SNI (Go).
- [`projectdiscovery/dsl#416`](https://github.com/projectdiscovery/dsl/pull/416) — Use parsed IP byte length in `GetRandomIPWithCidr` to prevent panic on IPv4-mapped IPv6 CIDRs (Go).
- [`projectdiscovery/utils#900`](https://github.com/projectdiscovery/utils/pull/900) — Include `::/128` and `64:ff9b:1::/48` in `ipv6InternalRanges` (Go).
- [`projectdiscovery/naabu#1921`](https://github.com/projectdiscovery/naabu/pull/1921) — Guard `GatewayMac` cache with `RWMutex` and match canonical IPv6 in `parseARPHardwareAddr` (Go).
- [`projectdiscovery/fastdialer#685`](https://github.com/projectdiscovery/fastdialer/pull/685) — Enforce `max` parameter with `>=` in `loadHostsFile` (Go).
- [`projectdiscovery/retryabledns#353`](https://github.com/projectdiscovery/retryabledns/pull/353) — Include `::/128` and `64:ff9b:1::/48` in `ipv6InternalRanges` (Go).
- [`projectdiscovery/httpx#2934`](https://github.com/projectdiscovery/httpx/pull/2934) — Route `-unsafe` requests through configured proxy (`#2929`, Go).
- [`scadastrangelove/awesome-ai-security-tools#441`](https://github.com/scadastrangelove/awesome-ai-security-tools/pull/441) — Add `agenttap` and `agentir` to `WATCHLIST.md`.

*(Also cherry-picked and merged upstream by maintainer in [`lestrrat-go/jwx#2514`](https://github.com/lestrrat-go/jwx/pull/2514) via `#2515`/`#2518`.)*

## Open Upstream Security PRs (51 Code/Rule/Schema)

### Supply Chain, Signing & Policy
- [`BaaRai/ARTEX#2029`](https://github.com/BaaRai/ARTEX/pull/2029) — Add offline `electron-fuses` hardening checker skill (Python stdlib, 14 unit tests; zero target execution or network calls).
- [`rustsec/rustsec#1814`](https://github.com/rustsec/rustsec/pull/1814) — Emit matching SARIF rule ID for `WarningKind::Notice` warnings without an advisory (Rust).
- [`sigstore/sigstore-rs#682`](https://github.com/sigstore/sigstore-rs/pull/682) — Enforce `digitalSignature` KeyUsage bit in `verify_key_usages` (Rust).
- [`sigstore/sigstore-go#748`](https://github.com/sigstore/sigstore-go/pull/748) — Guard nil entry and inclusion proof fields in `pkg/tlog` (Go).
- [`sigstore/fulcio#2591`](https://github.com/sigstore/fulcio/pull/2591) — Validate Kubernetes namespace and serviceaccount claims in SAN URI (Go).
- [`sigstore/rekor#3138`](https://github.com/sigstore/rekor/pull/3138) — Fix `SignedNote.Verify` to accept any valid matching signature on multi-signed notes/checkpoints (Go).
- [`sigstore/gitsign#937`](https://github.com/sigstore/gitsign/pull/937) — Preserve missing trailing newline in `SplitCommit` and `SplitTag` raw object parsing (Go).
- [`open-policy-agent/conftest#1511`](https://github.com/open-policy-agent/conftest/pull/1511) — Escape CR/LF in GitHub Actions and Azure DevOps log commands (Go).
- [`notaryproject/notation-go#620`](https://github.com/notaryproject/notation-go/pull/620) — Reject `.` and `..` in `internal/file.IsValidFileName` (Go).
- [`in-toto/witness#840`](https://github.com/in-toto/witness/pull/840) — Guard `reflect.Value.IsNil` in `LoadPolicy` for value-receiver clients (Go).
- [`in-toto/attestation#645`](https://github.com/in-toto/attestation/pull/645) — Fix `TypeError` in Python SCAI `AttributeReport.copy_from_pb` (`#615`, Python).
- [`spdx/tools-golang#335`](https://github.com/spdx/tools-golang/pull/335) — Lowercase SHA-1 values in `GetVerificationCode` per SPDX 2.3 §3.9.4 (Go).
- [`openvex/go-vex#302`](https://github.com/openvex/go-vex/pull/302) — Ignore empty identifiers and hashes in `Component.Matches` (Go).
- [`openvex/go-vex#308`](https://github.com/openvex/go-vex/pull/308) — Skip non-string CSAF 2.0 `product_identification_helper` fields on decode (`#306`, Go).
- [`openvex/go-vex#309`](https://github.com/openvex/go-vex/pull/309) — Keep distinct CSAF `product_id` entries that share an identification helper (`#307`, Go).
- [`secure-systems-lab/go-securesystemslib#183`](https://github.com/secure-systems-lab/go-securesystemslib/pull/183) — Fix slice-aliasing bug skipping/duplicating providers in `dsse.VerifyAndDecode` (Go).
- [`ossf/scorecard#5581`](https://github.com/ossf/scorecard/pull/5581) — Detect `toJSON()` of untrusted `github.event.*` parent objects in `Dangerous-Workflow` (Go).
- [`apache/casbin#1784`](https://github.com/apache/casbin/pull/1784) — Prevent cache key collisions in `GenerateGFunction` via length-prefixed encoding (Go).
- [`open-policy-agent/opa-envoy-plugin#930`](https://github.com/open-policy-agent/opa-envoy-plugin/pull/930) — Add gRPC unary/stream panic recovery interceptors (`#925`, Go).
- [`aquasecurity/trivy-checks#710`](https://github.com/aquasecurity/trivy-checks/pull/710) — Preserve `ARG` values containing `=` in `DS-0031` (`split_args`, Rego).
- [`aquasecurity/trivy-checks#711`](https://github.com/aquasecurity/trivy-checks/pull/711) — Match email and IBAN against full value and drop broad passport regex in `KSV-01010` (Rego).
- [`anchore/stereoscope#807`](https://github.com/anchore/stereoscope/pull/807) — Memoize and prune backward-link fan-out on indexed globs (`#774`, Go).

### Auth, Crypto, TLS & Web/Network Security
- [`authlib/joserfc#140`](https://github.com/authlib/joserfc/pull/140) — Enforce empty `values=[]` allowlist in `BaseClaimsRegistry.check_value` (Python).
- [`authlib/authlib#1114`](https://github.com/authlib/authlib/pull/1114) — Reject truncated percent-escapes in `url_decode` and trailing newlines in PKCE regexes (Python).
- [`smallstep/pkcs7#71`](https://github.com/smallstep/pkcs7/pull/71) — Bound definite-length BER children to parent content slice (Go).
- [`zmap/zcrypto#563`](https://github.com/zmap/zcrypto/pull/563) — Return errors instead of panicking on empty revocation URL slices in `verifier` (Go).
- [`go-ldap/ldap#670`](https://github.com/go-ldap/ldap/pull/670) — Fix `foldRune` to return the canonical rune across `SimpleFold` cycles (Go).
- [`cloudflare/gokey#92`](https://github.com/cloudflare/gokey/pull/92) — Reject short seeds in `unwrapSeed` instead of panicking on `seed[:12]` (Go).
- [`certbot/josepy#295`](https://github.com/certbot/josepy/pull/295) — Raise `DeserializationError` on malformed `JWS.from_json` inputs (Python).
- [`cloudflare/cfssl#1481`](https://github.com/cloudflare/cfssl/pull/1481) — Fix nil `*net.IPNet` entries, short-slice panics, and non-canonical IPv6 keys in `whitelist` `UnmarshalJSON` (Go).
- [`corazawaf/coraza#1935`](https://github.com/corazawaf/coraza/pull/1935) — Fix two `t:normalisePathWin` traversal bypasses (dot-space trimming and re-normalization after ADS stripping, Go).
- [`microcosm-cc/bluemonday#236`](https://github.com/microcosm-cc/bluemonday/pull/236) — Anchor `scope` and `nowrap` regexps in `AllowTables` (Go).
- [`doyensec/safeurl#16`](https://github.com/doyensec/safeurl/pull/16) — Set `Content-Type` header in `WrappedClient.Post` (Go).
- [`projectdiscovery/nuclei#9128`](https://github.com/projectdiscovery/nuclei/pull/9128) — Make `CompileMatchers` and `CompileExtractors` idempotent and prevent hex-word re-decoding (`#9084`, Go).

### DFIR, Threat Intelligence & Detection
- [`ForensicArtifacts/artifacts#703`](https://github.com/ForensicArtifacts/artifacts/pull/703) — Add opt-in `--check-globstar-depth` validator flag to catch bare `**` paths (`#702`, Python).
- [`oasis-open/cti-python-stix2#651`](https://github.com/oasis-open/cti-python-stix2/pull/651) — Anchor full MD6 digest alternation in `check_hash` (Python).
- [`MISP/PyMISP#1534`](https://github.com/MISP/PyMISP/pull/1534) — Parse `;base64` only in the metadata header of `DataURLObject` (Python).
- [`VirusTotal/vt-py#236`](https://github.com/VirusTotal/vt-py/pull/236) — Honor resume cursor offset, `limit=0`, and empty pages in `Iterator` (Python).
- [`decalage2/oletools#903`](https://github.com/decalage2/oletools/pull/903) — Eliminate quadratic ReDoS in `msodde` CSV/XML DDE matching (`#875`, Python).
- [`chainguard-dev/malcontent#1881`](https://github.com/chainguard-dev/malcontent/pull/1881) — Add Azure, Oracle Cloud, Alibaba Cloud, and DigitalOcean `discover/cloud` metadata YARA rules (`#1813`).
- [`falcosecurity/rules#414`](https://github.com/falcosecurity/rules/pull/414) — Expand `Contact cloud metadata service from container` to cover ECS, Alibaba Cloud, and IPv6 IMDS endpoints.
- [`cilium/tetragon#6317`](https://github.com/cilium/tetragon/pull/6317) — Ignore zero-address undefined weak module symbols on Canonical Livepatch hosts (`#6296`, Go).
- [`SigmaHQ/sigma#6824`](https://github.com/SigmaHQ/sigma/pull/6824) — Add Windows and Linux `ELECTRON_RUN_AS_NODE` abuse detection rules.
- [`SigmaHQ/sigma#6825`](https://github.com/SigmaHQ/sigma/pull/6825) — Add Windows and Linux Git config command execution persistence rules.
- [`SigmaHQ/sigma#6826`](https://github.com/SigmaHQ/sigma/pull/6826) — Add Windows and Linux `NODE_OPTIONS` module preloading detection rules.
- [`tclahr/uac#486`](https://github.com/tclahr/uac/pull/486) — Add `aider.yaml`, `windsurf.yaml`, and `zed.yaml` AI coding agent artifacts (Linux and macOS).
- [`EricZimmerman/SQLECmd#125`](https://github.com/EricZimmerman/SQLECmd/pull/125) — Add Cursor IDE Agent Sessions SQLMap (`state.vscdb`, `cursorDiskKV`).
- [`RyanDFIR/hindsight#516`](https://github.com/RyanDFIR/hindsight/pull/516) — Apply temp copy and `--no_copy` to Firefox non-SQLite files (`#438`, Python).
- [`fox-it/dissect.target#2028`](https://github.com/fox-it/dissect.target/pull/2028) — Add Claude Code CLI forensic artifacts plugin (`history.jsonl`, redacted `mcpServers`, and permission rules).
- [`fox-it/dissect.target#2033`](https://github.com/fox-it/dissect.target/pull/2033) — Format registry key message in `UnsupportedPluginError` in `MSOffice` and `LSAPlugin` (`#2030`, Python).
- [`fox-it/dissect.regf#48`](https://github.com/fox-it/dissect.regf/pull/48) — Fix inverted `RegistryHive.dirty` header checksum check (`#46`, Python).
- [`williballenthin/python-registry#119`](https://github.com/williballenthin/python-registry/pull/119) — Decode with explicit `utf-16le` instead of BOM-sniffing `utf16` in `decode_utf16le` (Python).
- [`fox-it/dissect.regf#49`](https://github.com/fox-it/dissect.regf/pull/49) — Fix subkey lookup casing (`IndexLeaf`), `hashname()` per-character uppercasing (`'ß'`), and stale-hint fallback (`#42`, Python).

## Security Reporting

To report a vulnerability in any `h4-labs` repository, use GitHub Private Vulnerability Reporting on the affected repository.

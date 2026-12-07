# Awesome MCP Security & Supply-Chain Verification

A curated, vendor-neutral index of open-source scanners, specifications, empirical censuses, and hardening guides for the **Model Context Protocol (MCP)**.

> **Publisher & Neutrality Disclosure:** Maintained by **CSOAI — Council of AI** (`CSOAI Ltd`, UK `16939677`). First-party Council of AI instruments are explicitly marked `[First-Party]` below; Council of AI measures and never certifies, never ranks its own packages in external benchmarks, and keeps verification free forever.

---

## 1. Static, Dynamic & CI Scanners

- **[Invariant Labs `mcp-scan`](https://github.com/invariantlabs-ai/mcp-scan)** — Runtime and static inspection for tool-poisoning, rug-pulls, and cross-origin shadowing in local MCP client configurations.
- **[Cisco AI Defense `mcp-scanner`](https://github.com/cisco-ai-defense/mcp-scanner)** — Multi-engine YARA, AST, and specification analyzer for MCP servers and tool definitions.
- **[`CSOAI-ORG/councilof-ai/actions/mcp-audit`](https://github.com/CSOAI-ORG/councilof-ai/tree/master/actions/mcp-audit)** `[First-Party]` — Zero-dependency Python 3.10+ AST and manifest verifier catching Declared-vs-Observed tool side-effect mismatches (`read-only` docstrings/hints on tools invoking `POST`/`PUT`/`DELETE`, file writes, `subprocess`, or SQL mutations), missing `ctx.elicit` confirmation gates, and `server.json` / `.mcp.json` drift; emits an offline-verifiable RFC 8785 (JCS) Measurement Capsule.

---

## 2. Empirical Registry Censuses & Reproducible Datasets

- **[Official MCP Registry Complete Population Census (`83,110` External Servers)](https://github.com/CSOAI-ORG/councilof-ai/tree/master/docs/research/mcp-registry-census-2026-12-07)** `[First-Party]` — Byte-pinned RFC 8785 (JCS) Measurement Capsule (`f6215e7b…`) covering 100% of active `version=latest` entries in `registry.modelcontextprotocol.io` and `26,922` live `npm`/`pypi` package probes (`37.97%` missing source-repository URLs, `0` whole-package 404s, `19` missing/yanked release versions, `3` localhost/probe remotes). Live browser WebCrypto verifier: <https://councilof.ai/benchmarks/mcp-registry-census.html> · JSON API: [`GET https://councilof.ai/api/mcp-census`](https://councilof.ai/api/mcp-census).

---

## 3. Specifications, Threat Taxonomies & Cryptographic Provenance

- **[Model Context Protocol Specification — Security & Trust](https://modelcontextprotocol.io/specification/)** — Normative MCP host user-confirmation, tool-annotation (`readOnlyHint`, `destructiveHint`), and elicitation guidance.
- **[SlowMist MCP Security Checklist](https://github.com/slowmist/MCP-Security-Checklist)** — Threat checklist covering prompt injection via tool descriptions, credential leakage, and multi-MCP privilege escalation.
- **[IETF SCITT Architecture (`RFC 9943`) & COSE Receipts (`RFC 9942`)](https://www.rfc-editor.org/rfc/rfc9943)** — Standards-track transparency service and receipt substrate for signed software and agent supply-chain statements.
- **[Action State Group — `agent-action-capsule`](https://github.com/action-state-group/agent-action-capsule)** — Individual IETF Internet-Draft (`draft-mih-scitt-agent-action-capsule`) and multi-language Class-1 conformance corpus for digest-committed agent action and refusal records.
- **[Council of AI — `draft-templeman-scitt-measurement-capsule`](https://datatracker.ietf.org/doc/draft-templeman-scitt-measurement-capsule/)** `[First-Party]` — Individual IETF Internet-Draft defining content-addressed RFC 8785 (JCS) + Ed25519 measurement records with mandatory `not_measured` accounting and two-receiver signed corrections.

---

## 4. Identity, Credentials & Payment Rail Verification

- **[`eudi-wallet-mcp` (`v2.0+`)](https://github.com/CSOAI-ORG/eudi-wallet-mcp)** `[First-Party]` — Open-source MIT eIDAS 2.0 / EUDI ARF v1.7 MCP server implementing fail-closed Ed25519 (`eddsa-jcs-2022`) proofs, RFC 9901 SD-JWT 128-bit salted selective disclosure, and W3C Bitstring Status Lists.
- **[`x402` Measurement Profile (`#4563`)](https://github.com/x402-foundation/x402/pull/4563)** `[First-Party Proposal]` — Signed JCS + Ed25519 conformance fixtures and HTTP challenge-envelope observer for HTTP `402` payment-gated agent endpoints.

---

## Contributing

Pull requests adding open-source MCP scanners, academic papers, CVE/advisory corpora, or reproducible empirical datasets are welcome. Entries must link public source code or reproducible artifacts; vendor marketing pages and paid certification badges are out of scope.

Maintained fork of [gorilla/websocket](https://github.com/gorilla/websocket). It applies security patches and maintenance fixes on top of upstream. Part of the [Dark Gravity](https://github.com/lgcorzo/rust_CACD_autonomous_factory) factory. License: BSD-2-Clause.

# Gorilla WebSocket (`@lgcorzo/websocket`)

[![Go Reference](https://pkg.go.dev/badge/github.com/lgcorzo/websocket.svg)](https://pkg.go.dev/github.com/lgcorzo/websocket)
[![Go](https://github.com/lgcorzo/websocket/actions/workflows/go.yml/badge.svg)](https://github.com/lgcorzo/websocket/actions/workflows/go.yml)
[![VulnCheck](https://github.com/lgcorzo/websocket/actions/workflows/vulncheck.yml/badge.svg)](https://github.com/lgcorzo/websocket/actions/workflows/vulncheck.yml)

Gorilla WebSocket is a high-performance [Go](https://go.dev/) implementation of the [WebSocket](https://www.rfc-editor.org/rfc/rfc6455.txt) protocol.

---

## 🌌 Dark Gravity Factory & Sovereign Support

### Rationale & Mission
As part of the **Sovereign MinIO Ecosystem** (part of the `@lgcorzo` Sovereign Storage & Dark Gravity ecosystem), this repository (`lgcorzo/websocket`) serves as the core low-latency duplex networking engine powering real-time streaming, console management, and asynchronous event notifications across the **Dark Gravity** autonomous AI factory and sovereign production infrastructure.

- **Full Supply-Chain Autonomy:** Zero reliance on upstream breaking license changes, external ownership shifts, or unannounced deprecations.
- **Dark Gravity Factory Core Integration:** Essential networking layer powering duplex communication for autonomous AI agents, high-throughput storage management, cryptographic key operations, and real-time event pipelines.
- **Compliance & Security:** Actively maintained under strict sovereign SLAs ensuring zero-CVE vulnerabilities and compliance with the EU AI Act, SOC 2 Type II, and ISO 25059 standards.
- **Ecosystem Interoperability:** Native integration across all 38 repositories in the `@lgcorzo` sovereign stack (MinIO Server, MC, KES, Operator, DirectPV, Management Console, SIMD libraries, etc.).

---

<!--DG:ECOSYSTEM-POINTER-->
## Dark Gravity & Sovereign Storage Ecosystem

This repository is an actively maintained component of the **@lgcorzo Sovereign Storage & Dark Gravity Portfolio** (`63` public repositories: `61` active + `2` archived; `22` non-fork + `41` forks, with `lgcorzo/kes` archived `FROZEN_READONLY`).

Rather than duplicating the full multi-repository catalog inside each fork, the canonical, CI-verified repository map and fork governance policy are maintained in one place:
- **Canonical Repository Map**: <https://lgcorzo.github.io/REPOSITORIES.md>
- **Fork Governance & Policy**: <https://lgcorzo.github.io/fork-policy.html>
- **Unified Ecosystem Portal**: <https://lgcorzo.github.io/start-here/>
<!--/DG:ECOSYSTEM-POINTER-->

---

## 🔄 Maintenance Plan & CI/CD Pipeline

```mermaid
graph TD
    A[Upstream / Sovereign Source] -->|Automated Sync & Vulnerability Scan| B(lgcorzo CI/CD Pipeline)
    B -->|CodeQL & Govulncheck| C{Security Verification}
    C -->|Pass| D[Build Matrix & Multi-OS Unit Tests]
    C -->|Fail| E[Automated Issue & SLA Alert]
    D -->|Pass| F[Release Artifacts / Tag Sovereign Version]
    F -->|Deploy| G[Dark Gravity Autonomous AI Factory]
```

---

## 📖 Documentation & Examples

- [API Reference](https://pkg.go.dev/github.com/lgcorzo/websocket)
- [Chat Example](https://github.com/lgcorzo/websocket/tree/master/examples/chat)
- [Command Example](https://github.com/lgcorzo/websocket/tree/master/examples/command)
- [Echo Client and Server Example](https://github.com/lgcorzo/websocket/tree/master/examples/echo)
- [File Watch Example](https://github.com/lgcorzo/websocket/tree/master/examples/filewatch)

---

## 📦 Installation

```bash
go get github.com/lgcorzo/websocket
```

---

## 🧪 Protocol Compliance

The Gorilla WebSocket package passes the server tests in the [Autobahn Test Suite](https://github.com/crossbario/autobahn-testsuite) using the test harness in the [examples/autobahn](https://github.com/lgcorzo/websocket/tree/master/examples/autobahn) subdirectory.

---

### Fork Maintenance & Agent Transparency

- **Changes vs. Upstream:** Security dependency updates, CI/CD workflow fixes, and CodeQL remediation are tracked in the [commit history](https://github.com/lgcorzo/websocket/commits) and [Pull Requests](https://github.com/lgcorzo/websocket/pulls?q=is%3Apr).
- **Agent Tagging (`[agent]`):** Commits and pull requests generated automatically by agents in the Dark Gravity pipeline are prefixed with `[agent]` to distinguish automated maintenance from manual work.

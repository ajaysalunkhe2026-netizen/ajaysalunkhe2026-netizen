# Ajay Salunkhe

Independent builder and researcher exploring **Post-Quantum Cryptography (PQC) migration**.

I focus on practical engineering questions around cryptographic discovery, migration planning, TLS 1.3 hybrid key exchange, and the operational cost of adopting post-quantum cryptography.

My working principle is simple: **separate what a specification says, what a calculation derives, and what a real system has measured.** I aim to make project scope, evidence, limitations, and unfinished work explicit.

## Current focus

- Cryptographic asset discovery and evidence-backed inventory.
- PQC migration engineering and implementation constraints.
- TLS 1.3 handshake behaviour, hybrid key shares, and resumption.
- Measuring wire-size and operational changes against a named baseline.
- Clear limits around static analysis, benchmark results, and production readiness.

## Selected projects

### [SUSTUM PQC Checker](https://github.com/ajaysalunkhe2026-netizen/SUSTUM-PQC-Checker)
An early-stage static-analysis lab prototype that identifies selected cryptography-related indicators in source code and dependency manifests, maps them to advisory information, and produces a CycloneDX-formatted JSON inventory candidate.

**Status:** Development prototype. Detection is heuristic and incomplete; it is not a complete cryptographic estate inventory, compliance certificate, or production security product.

The maintained development work is on the `stage2-4-browser-native-clean` branch. The repository's default `main` branch is an older implementation.

### [PQC Migration — Actual Cost](https://github.com/ajaysalunkhe2026-netizen/Quantum-Inspired-Migration-Actual-Cost)
A documentation-first lab defining how to measure PQC migration overhead against explicit baselines. It currently documents key-share size comparisons, TLS handshake and resumption considerations, measurement boundaries, and evidence requirements.

**Status:** Research methodology and specification-derived calculations. No implementation benchmark, packet-capture result, latency result, or operational performance measurement is currently claimed.

## Evidence and engineering principles

- No synthetic results presented as real measurements.
- No percentage savings or performance claims without a documented baseline and method.
- Static indicators are not proof of runtime cryptographic use.
- A successful test on one path does not establish universal compatibility.
- Limitations and validation status belong alongside results.

## Find me

- Website: [ajaysalunkhe.com](https://www.ajaysalunkhe.com)
- GitHub: [@ajaysalunkhe2026-netizen](https://github.com/ajaysalunkhe2026-netizen)

---

*Independent work. Research in progress. Evidence over hype.*

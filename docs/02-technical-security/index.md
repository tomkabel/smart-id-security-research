---
title: Technical Security
---

# Technical Security

> **Nature:** Detailed technical assessments, vulnerability analysis, and attack vector documentation. These documents provide the technical depth behind the core research findings.

## Contents

- [Vulnerability Analysis](./vulnerability-analysis.md) — Critical analysis of SK ID Solutions' "Additional Security Measures" documentation, demonstrating how proposed mitigations fail against modern attack techniques.
- [QRLJacking Analysis](./qrljacking-analysis.md) — Detailed technical description of the QRLJacking vulnerability and Dynamic Browser-in-the-Browser (BITB) attack, including system architecture and proof-of-concept design.
- [Convenience vs Security](./convenience-vs-security.md) — Multi-perspective analysis of the trade-off between user convenience and security in Smart-ID and Smart-ID+, covering push notification risks, QR code flows, and architectural limitations.
- [Server-Side Session-Continuity Checking — The Sixth Fix](./server-side-session-continuity.md) — A vendor-neutral, RP-deployable complement to the Achilles-heel report's five remediations: server-side detection of the continuity break the signing-relay creates, scoped honestly to non-Smart-ID+ / attacker-initiated cross-device flows.
- [Accessibility-Service Abuse](./accessibility-service-abuse.md) — Class-of-attack disclosure: an Android Accessibility Service can automate on-device approval of the Smart-ID app, referencing SteroidID's proof of concept as existence proof only. No selectors, no code.

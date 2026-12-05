<div align="center">

<img src="assets/banner.svg" alt="Chaveiro Online — Engineering Case 008" width="100%" />

[Portfolio](https://github.com/hknorst) · [Knorst Labs](https://knorstlabs.com)

</div>

## 01 / Overview

A product development initiative for AI-assisted custom keychain design, connecting creative image generation to browser-side geometry and digital fabrication.

**Status:** Product development; historical evidence and design intent, not a production certification.

## 02 / Problem

Custom keychains require more than attractive artwork: the result must be translated into geometry suitable for fabrication. The project explores a workflow that separates creative generation from deterministic geometry processing.

## 03 / Architecture

<img src="assets/architecture.svg" alt="Conceptual component roles" width="100%" />

The documented architecture assigns artwork generation to OpenAI, with manufacturing constraints in the generation brief. The browser handles vectorization, 3D geometry, preview, configuration and export. A FastAPI backend is intended to manage authentication, subscriptions, credits and API access; PostgreSQL and MinIO are designated for structured records and artwork/files respectively. This describes the documented design, not a verified deployed SaaS.

## 04 / Engineering decisions

Keep generative artwork separate from deterministic geometry. Perform geometry processing in the browser rather than using the server as a 3D engine. Treat geometry checks, credit accounting and artifact ownership as explicit requirements. AI output alone is not evidence of manufacturability.

<img src="assets/workflow.svg" alt="Target workflow" width="100%" />

## 05 / Validation

The October 2026 design discussion established the division between browser geometry and backend orchestration. No fresh code audit, physical print validation, AI quality benchmark or completed SaaS integration is available for this showcase.

## 06 / Limitations and next steps

Physical printability, geometry robustness, export fidelity, per-generation cost and SaaS integration remain to be validated. No success rate, latency, customer count or manufacturing yield is claimed.

Build a repeatable geometry test corpus; verify mesh validity and export fidelity; print representative samples; benchmark artwork quality and generation cost; validate credit accounting and tenant isolation.

## 07 / Documentation

- [Project background](docs/project-background.md)
- [Architecture](docs/architecture.md)
- [Engineering decisions](docs/engineering-decisions.md)
- [Validation and evidence](docs/validation.md)
- [Known limitations](docs/known-limitations.md)
- [Roadmap](docs/roadmap.md)

---

Public technical showcase only. Proprietary implementation, credentials, personal data and operational configuration are excluded. No license is granted for proprietary code.

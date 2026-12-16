# Threat & Vulnerability Taxonomy for AI-Based Predictive Maintenance

Structured summary of the taxonomy developed in:

*Cybersecurity in AI-Based Predictive Maintenance: A Focused Review of Threats, Vulnerabilities, and Defense Mechanisms.* International Journal of Advanced Research, 3(6), 2026. [Paper](https://ijournalar.com/site/index.php/ijar/article/view/1928)

The PdM pipeline is organized into four stages. Each stage has a distinct attack surface.

## Stage 1 — Sensors & Data Acquisition

| Threat | Vulnerability | Defense |
|---|---|---|
| Sensor spoofing / false data injection | Unauthenticated sensor channels; physically exposed devices | Sensor authentication, redundant/cross-checked sensors, anomaly checks at ingestion |
| Sensor tampering | Field devices accessible to insiders or third-party technicians | Tamper-evident hardware, access logging, periodic calibration audits |
| Eavesdropping on telemetry | Unencrypted industrial protocols | Encrypted transport (TLS/DTLS), network segmentation |

## Stage 2 — Data Pipelines & Storage

| Threat | Vulnerability | Defense |
|---|---|---|
| Training-data poisoning | Open ingestion paths; unvetted third-party data | Data provenance tracking, robust validation, outlier screening before training |
| Data manipulation in transit or at rest | Weak access control on historians and data lakes | Integrity checks (hashing/signing), least-privilege access, immutable audit logs |
| Proprietary data leakage | Overly broad sharing with vendors and cloud services | Data classification, minimization, contractual and technical access controls |

## Stage 3 — ML Models

| Threat | Vulnerability | Defense |
|---|---|---|
| Adversarial examples against failure classifiers | Models exposed to attacker-influenced inputs | Adversarial training, input sanitization, ensemble and consistency checks |
| Model extraction / theft | Query access to prediction APIs | Rate limiting, query monitoring, watermarking |
| Model inversion / membership inference | Overly detailed model outputs | Output minimization, differential privacy where feasible |
| Backdoored models | Unverified third-party or pre-trained components | Model provenance, reproducible training, pre-deployment testing |

## Stage 4 — Decisions & Actuation

| Threat | Vulnerability | Defense |
|---|---|---|
| Suppressed or forged maintenance alerts | Single-channel alerting; no independent verification | Multi-channel alerting, alert integrity checks, human-in-the-loop for critical assets |
| Manipulated RUL estimates driving wrong schedules | Full trust in automated recommendations | Plausibility bounds, cross-model agreement checks, documented override procedures |
| Ransomware / disruption of maintenance systems | Flat networks joining IT and OT | IT/OT segmentation, offline backups, incident-response plans specific to maintenance systems |

## Cross-Cutting Themes (from the review)

1. **Data integrity is foundational** — most PdM-specific attacks reduce to corrupting what the model learns from or decides on.
2. **Physical consequences** — unlike purely informational systems, PdM attacks can cause equipment damage and safety incidents.
3. **Layered defense** — no single control covers the pipeline; security must span acquisition, data, model, and decision stages.
4. **Human oversight** — automated maintenance decisions for critical assets should remain reviewable and overridable.

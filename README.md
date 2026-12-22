# Cybersecurity in AI-Based Predictive Maintenance — Threats, Vulnerabilities, and Defense Mechanisms

Companion repository for the review paper:

> *Cybersecurity in AI-Based Predictive Maintenance: A Focused Review of Threats, Vulnerabilities, and Defense Mechanisms.* International Journal of Advanced Research, 3(6), October 2026.
> 📄 [Read the paper](https://ijournalar.com/site/index.php/ijar/article/view/1928)

## Overview

AI-based predictive maintenance (PdM) systems learn from sensor data to predict equipment failures — but the same connectivity and machine learning that make them powerful also make them targets. A compromised PdM system can hide real failures, fabricate false ones, or leak proprietary operational data.

This repository organizes the review's findings into a structured, reusable reference:

- **[TAXONOMY.md](TAXONOMY.md)** — the threat and vulnerability taxonomy: attack surfaces across the PdM pipeline (sensors and data acquisition, data pipelines, ML models, and decision systems), the vulnerabilities each surface exposes, and the defense mechanisms the literature proposes.

## Why It Matters

- PdM models are only as trustworthy as the sensor data they train on — **data integrity is a safety property**, not just an IT concern.
- Attacks on maintenance decisions have **physical consequences**: missed failures, unnecessary shutdowns, damaged equipment.
- Defenses must be layered across the whole pipeline; securing the model alone is not enough.

## Contents

| File | Description |
|---|---|
| `TAXONOMY.md` | Threats, vulnerabilities, and defenses by pipeline stage |

## Author

**Muzzamil Pathan** — PhD Candidate in Software Development, University of Fairfax
🌐 [muzzamilpathan.com](https://muzzamilpathan.com) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=ctSanOMAAAAJ) · [ORCID](https://orcid.org/0009-0002-2578-6188)

## How to Cite

Pathan, M. (2026). Cybersecurity in AI-Based Predictive Maintenance: A Focused Review of Threats, Vulnerabilities, and Defense Mechanisms. International Journal of Advanced Research (IJAR), 3(6), October 25, 2026.

## Scope and Limitations

This repository is a documentation companion to the focused review above. It organizes the review's discussion of threats, vulnerabilities, and defense mechanisms for AI-based predictive maintenance; it does not present new experiments, code, datasets, or results. Readers should consult the published paper for its full scope, methods, and limitations, and should not treat this summary as a substitute for the paper or for a site-specific security assessment.

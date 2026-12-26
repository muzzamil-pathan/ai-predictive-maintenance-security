# Defense Checklist by Pipeline Stage

A practical reading aid for the taxonomy in this repository, derived from the stage-by-stage summary in [TAXONOMY.md](TAXONOMY.md). It reorganizes the review's threat, vulnerability, and defense-mechanism scope into checks a team can walk through; it reports no new experiments, datasets, or results.

Companion paper: *Cybersecurity in AI-Based Predictive Maintenance: A Focused Review of Threats, Vulnerabilities, and Defense Mechanisms*, International Journal of Applied Research, Vol. 3, No. 6, October 25, 2026.

## 1. Sensor and edge layer

- [ ] Are sensor identities authenticated, so readings can be attributed to a known device?
- [ ] Is sensor tampering or spoofing detectable before readings enter the pipeline?
- [ ] Are edge devices kept patched and access-controlled?

## 2. Data transmission

- [ ] Is telemetry encrypted in transit, including on industrial protocols?
- [ ] Are man-in-the-middle and replay risks addressed for machine-to-cloud links?
- [ ] Are network segments separating operational technology from IT enforced?

## 3. Data storage and preprocessing

- [ ] Is stored training and telemetry data protected against poisoning and unauthorized modification?
- [ ] Are feature pipelines versioned, so corrupted or shifted features can be traced?
- [ ] Is access to historical failure data limited to authorized roles?

## 4. Model training

- [ ] Is training data screened for poisoning and backdoor patterns?
- [ ] Are model artifacts signed and their provenance recorded?
- [ ] Are training environments isolated from production systems?

## 5. Model inference and deployment

- [ ] Is the deployed model protected against adversarial inputs and evasion?
- [ ] Are model-extraction and API-abuse risks rate-limited and monitored?
- [ ] Can a compromised model be rolled back to a known-good version?

## 6. Decision and maintenance action

- [ ] Are maintenance recommendations reviewed before safety-critical action is taken?
- [ ] Is there an audit trail from sensor reading to maintenance decision?
- [ ] Are false-alarm and missed-failure patterns monitored for signs of manipulation?

## How to use this checklist

Walk the stages in order. For each unchecked item, note which threat in [TAXONOMY.md](TAXONOMY.md) it corresponds to and which defense mechanism family addresses it. The point of the review's framing is that a predictive-maintenance model is only as trustworthy as the weakest stage feeding it.

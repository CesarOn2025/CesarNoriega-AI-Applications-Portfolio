# AI Applications Portfolio – Cesar Noriega

## Overview
Applied Artificial Intelligence portfolio showcasing industrial, Operational Technology (OT) cyber defense, and predictive maintenance solutions built during the AAS in Artificial Intelligence program at Houston Community College (ITAI 2277).

---

## Featured Projects

### 1. TerraModel — Multi-Agent OT Cyber Defense Prototype
- **Problem:** Connected warehouse PLCs and autonomous robots face network floods (DoS) and unauthorized motion commands, while fixed evaluation sets hide false alarms and missed attacks.
- **Solution:** Built Keras/TensorFlow neural detectors for network anomalies (Agent 1, 15 flow features) and robot joint/command integrity (Agent 3, 7 kinematic features), paired with CISA KEV vulnerability ranking (Agent 2) and standards-aligned orchestration (**MITRE ATT&CK for ICS**, **NIST CSF**, **IEC 62443**, **D3FEND**).
- **Key Result:** Threshold calibration (0.50 → 0.70) reduced false positives from 75% to 25% while maintaining 100% attack recall on an unpinned stochastic evaluation harness.

### 2. HVAC Predictive Maintenance
- **Problem:** Unplanned mechanical failures in marine and industrial HVAC systems cause costly downtime.
- **Solution:** Engineered Python and Google Colab anomaly detection workflows analyzing temperature, vibration, and humidity telemetry to flag early equipment degradation.

---

## Key Course Notes & Concepts Covered
- **Threshold Calibration & Operational Trade-Offs:** High recall alone is insufficient in operations if false-positive rates overwhelm operators; precision, recall, F1, and false-positive rates must be evaluated separately.
- **Honest Model Evaluation:** Strict separation of ground-truth labels (`attack_active`) from input features and unpinned random seeds prevent data leakage and cherry-picked metrics.
- **Domain Feature Engineering:** Combining physical/kinematic engineering knowledge with neural networks improves anomaly isolation in industrial systems.

---

## Tools & Important Resources
- **Frameworks & Languages:** [Python](https://www.python.org/), [TensorFlow / Keras](https://www.tensorflow.org/), [Scikit-learn](https://scikit-learn.org/), [Google Colab](https://colab.research.google.com/)
- **Industrial & Security Standards:** [MITRE ATT&CK for ICS](https://attack.mitre.org/matrices/ics/), [CISA Known Exploited Vulnerabilities (KEV)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

---

## Contact
- **Name:** Cesar Noriega
- **Email:** antonio.noriega.2021@gmail.com
- **GitHub:** [@CesarOn2025](https://github.com/CesarOn2025)

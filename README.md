# Quantum Novelty and Anomaly Detection Validation Study

## Overview

This repository contains a validation study comparing CNN, LSTM, and Quantum VQC prediction behaviour for anomaly detection.

The main purpose of the study is to examine whether the Quantum model can identify true anomalies missed by both CNN and LSTM and whether this detection behaviour appears again on new, non-overlapping samples.

The study does not claim that Quantum outperforms CNN or LSTM. The focus is on investigating a possible complementary Quantum-only anomaly detection signal.

---

## Main Research Question

**Can the Quantum model detect true anomalies missed by both CNN and LSTM, and can this behaviour repeat on new data?**

---

## Models Studied

### CNN

CNN is used to learn local patterns and combinations from prepared input features.

### LSTM

LSTM is used to learn dependency patterns using its memory-based structure.

### Quantum VQC

The Variational Quantum Classifier uses prepared feature values in a trainable quantum circuit for classification.

The three models may therefore produce different predictions for some samples.

---

## Study Workflow

The validation work is organised into four main notebooks.

### Notebook 11 - Quantum Novelty Feature Analysis

This notebook analyses true anomalies detected by the Quantum model but missed by both CNN and LSTM.

The original comparison identified:

- 7 Quantum-only true anomaly recoveries
- 85 Quantum-only false alarms

The Quantum-only recoveries were compared with false alarms, classical detections, and missed samples.

Repeated feature differences were studied to understand the behaviour of the recovered anomalies.

---

### Notebook 12 - Selective Quantum Review Validation

This notebook investigates whether a selective feature-based rule can retain useful Quantum detections while reducing false alarms.

A five-feature rule was studied using:

- `sttl`
- `ct_state_ttl`
- `stcpb`
- `dtcpb`
- `ct_srv_src`

On the discovery sample:

- All 7 Quantum-only true recoveries were retained.
- Quantum-only false alarms were reduced from 85 to 1.
- The observed false-alarm reduction was approximately 98.82%.

The rule was treated as a discovery-stage candidate and required independent validation.

---

### Notebook 13 - Independent Selective Quantum Validation

This notebook tests the frozen five-feature rule on a new non-overlapping sample.

A new validation set of 2,000 samples was created after excluding the original discovery sample IDs.

Validation conditions:

- New validation samples: 2,000
- Discovery sample overlap: 0
- New Quantum-only true recoveries: 1
- New Quantum-only false alarms: 477

The Quantum model again detected one true anomaly missed by both CNN and LSTM.

However, the original frozen rule did not retain the new true recovery.

The new recovery matched only 3 of the required 5 frozen features.

---

### Notebook 14 - Quantum Recovery Pattern Stability

This notebook investigates why the frozen five-feature rule failed on the new Quantum-only recovery.

The original 7 Quantum-only recoveries were compared with the new Quantum-only recovery.

A total of 47 prepared features were analysed.

Results:

- 32 features remained within the observed original recovery ranges.
- 15 features were outside the original observed ranges.
- `stcpb` and `dtcpb` were outside the frozen five-feature ranges.

The analysis also identified 15 repeated candidate features from the comparison between Quantum true recoveries and Quantum false alarms.

These candidate features are intended for further validation and are not presented as a final selection rule.

---

## Candidate Novelty Factor

The candidate novelty factor observed in this study is the repeated detection of true anomalies by the Quantum model that were missed by both CNN and LSTM.

The original analysis identified 7 Quantum-only true recoveries.

A new non-overlapping validation sample produced 1 additional Quantum-only true recovery.

Across the two analysis stages, 8 Quantum-only true recoveries were observed.

This repeated behaviour indicates a possible complementary Quantum-only detection signal.

The novelty candidate is not based on higher overall Quantum accuracy.

The current results do not establish Quantum superiority or a confirmed Quantum advantage.

---

## Key Findings

- CNN and LSTM showed stronger overall model performance.
- Quantum identified 7 true anomalies missed by both CNN and LSTM in the discovery sample.
- The discovery-stage selective rule retained all 7 Quantum-only recoveries.
- False alarms were reduced from 85 to 1 on the discovery sample.
- Quantum again identified 1 true anomaly missed by CNN and LSTM on a new non-overlapping sample.
- The new sample contained 477 Quantum-only false alarms.
- The frozen five-feature rule matched only 3 of 5 features for the new true recovery.
- The original selective rule was not stable on the new recovery.
- 32 of 47 prepared features remained within the earlier recovery ranges.
- 15 repeated candidate features were identified for further study.

---

## Repository Contents

```text
Quantum_Novelty_Validation/
|
|-- Notebooks/
|   |-- 11_Quantum_Novelty_Feature_Analysis.ipynb
|   |-- 12_Selective_Quantum_Review_Validation.ipynb
|   |-- 13_Independent_Selective_Quantum_Validation.ipynb
|   |-- 14_Quantum_Recovery_Pattern_Stability.ipynb
|
|-- Results/
|   |-- Notebook_11_Results/
|   |-- Notebook_12_Results/
|   |-- Notebook_13_Results/
|   |-- Notebook_14_Results/
|
|-- Report/
|   |-- Quantum_Novelty_Validation_Final_Report.docx
|
|-- Presentation/
|   |-- Quantum_Novelty_Validation_Final_Presentation.pptx
|
|-- README.md

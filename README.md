# Virtual Pacemapping — Simulated vs Clinical ECG Alignment for Arrhythmic Source Localisation

> **Archived research project · Documentation only · No code included**

**BEng Research Project — King's College London, April 2024**
Supervisors: Dr. Martin Bishop, Fernando Campos, Shuang Qian

---

## Overview

Ventricular tachycardia (VT) is a life-threatening arrhythmia that commonly arises from re-entrant circuits in scar tissue following myocardial infarction. Identifying the precise origin of VT is essential for guiding catheter ablation — but conventional pacemapping, the standard localisation technique, is semi-invasive, time-consuming, and anatomically limited.

This project investigates **virtual pacemapping**: a non-invasive computational alternative in which a patient-specific cardiac digital twin is used to simulate 12-lead ECGs at 1,000 ventricular sites. By comparing these simulated ECGs to a clinical VT recording, the most likely arrhythmic source can be identified — without touching the patient.

The core challenge addressed here is **signal alignment**: simulated and clinical ECGs differ in timing, amplitude, and sampling characteristics. This project develops and evaluates methods to align these signals robustly, and tests which combination of alignment strategy and correlation metric most accurately localises the known VT source.

---

## Clinical context

Patients with a history of myocardial infarction face elevated risk of sudden cardiac death via VT. Post-MI scar tissue creates distinct regions — dense infarct core, heterogeneous border zone, and healthy myocardium — which together form the substrate for re-entrant circuits. The exit site of this circuit is the target for ablation.

Conventional pacemapping maps this exit site by delivering electrical impulses through a catheter at multiple endocardial sites, comparing each resulting ECG to the clinical VT morphology. Virtual pacemapping replaces this procedure with a computational simulation, eliminating procedural risk and enabling exhaustive spatial coverage.

---

## Methods

### 1. QRS duration extraction and threshold refinement

Clinical ECG data was obtained from 94 patients via the UK Biobank (XML format, 500 Hz sampling rate).

A pre-existing QRS detection algorithm was evaluated and refined:

- Raw ECG signals pre-processed with a low-pass Butterworth filter
- Signals transformed from 12-lead ECG to vectorcardiogram (VCG) using the KORS regression matrix
- Spatial velocity computed as the Euclidean norm of the VCG gradient across X, Y, Z axes
- QRS onset and offset identified as points where spatial velocity crossed a threshold relative to its peak

The default threshold (0.15) produced 19 outliers. Iterative testing across thresholds from 0.10 to 0.29 identified **0.20** as optimal, reducing outliers from 19 to 4.

### 2. ECG alignment methods

Simulated ECGs were generated for 1,000 mesh nodes of a patient-specific cardiac digital twin. Four alignment strategies were evaluated:

| Method | Description |
|---|---|
| Standard (no shift) | Signals compared as-is |
| Peak alignment | Signals shifted to align highest-energy peaks |
| QRS start alignment | Both signals aligned at detected QRS onset |
| Iterative shifting | Exhaustive search over a defined shift window |

### 3. Correlation metrics

Four metrics evaluated across all 12 leads (two lowest excluded to reduce outlier influence):

- **Pearson's correlation coefficient** — linear signal similarity
- **L2 norm** — magnitude of difference vector
- **E12 correlation** — RMS of per-sample voltage differences
- **Dynamic Time Warping (DTW)** — elastic non-linear alignment

### 4. Evaluation

Best-correlated node for each method/metric combination compared to the clinically confirmed VT source using Euclidean distance in 3D mesh coordinates.

---

## Results

| Alignment | Pearson | L2 | E12 | DTW |
|---|---|---|---|---|
| Standard (no shift) | ✗ | ✗ | ✗ | ✓ |
| Peak aligned | ✗ | ✗ | ✓ | ✗ |
| QRS start aligned | ✓ | ✓ | ✓ | ✗ |
| Iterative shift | ✗ | ✗ | ✗ | ✗ |

**QRS start alignment was the most reliable method**, correctly localising the VT source with three of four correlation metrics. DTW succeeded without any shift but failed under all other alignment conditions.

---

## Key findings

- QRS start alignment is the most effective strategy for aligning simulated and clinical ECGs
- Pearson, L2, and E12 are reliable metrics when paired with QRS start alignment
- DTW is sensitive to artificial signal modifications — zero-padding and shifting disrupt its warping path
- Iterative shifting finds correlations in non-corresponding ECG segments, producing spuriously high values at incorrect locations
- Threshold selection for QRS detection is dataset-dependent — 0.20 outperformed the standard 0.15

---

## Repository contents

```
├── README.md
├── BEng_Final_Report.pdf          # Full thesis
├── BEng_Presentation.pptx         # Project presentation
```

> Note: Analysis scripts are not included in this repository. Full methodology is documented in the thesis PDF above.

---

## Tools and technologies

`Python 3.10` · `NumPy` · `SciPy` · `Matplotlib` · `dtaidistance` · `Google Colab`
Data: UK Biobank (94 patients) · Cardiac digital twin (1,000-node ventricular mesh)



## Author

**Diya Joseph** — BEng Biomedical Engineering, King's College London
[LinkedIn](https://linkedin.com/in/YOURUSERNAME) · [Email](mailto:YOUREMAIL)

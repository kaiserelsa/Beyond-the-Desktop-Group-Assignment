# Activity Recognition – Signal Analysis (Milestone 2)
**Group 3**

## Overview

This project is part of a course on mobile sensing and activity recognition. The goal of Milestone 2 is to record a labelled accelerometer dataset, analyse the raw signals in the time and frequency domain, apply appropriate filters, and extract first features for each activity. All work is contained in the Jupyter Notebook `filtering.ipynb`.

---

## Activities

Four activities of daily living (ADLs) were recorded and annotated:

| Activity | Motion Profile | Label |
|---|---|---|
| Squatting | Slow, large macro-movement | `Squat` |
| Eating | Rhythmic arm movement with sharp transitions | `Eating` |
| Toothbrushing | Fast, rhythmic micro-movements of the wrist | `Brush` |
| Taking Medication | Irregular short bursts with resting phases | `TakingMeds` |

---

## Dataset

- **Sensor:** Wrist-worn accelerometer (3-axis: X, Y, Z)
- **Sampling frequency:** 50 Hz
- **Format:** CSV files with columns `timestamp` (ms), `accX`, `accY`, `accZ`
- **Total duration:** ≥ 30 minutes (≥ 6 minutes per team member)
- **Annotation tool:** Label Studio (exported as `.json`)
- **Pseudonymisation:** Recordings are identified by ID only; no personal or medical data is included.

---

## Repository Structure

```
.
├── filtering.ipynb            # Main analysis notebook
├── activities_label_ann.json  # Label Studio annotations (activities)
├── medication_label_ann.json  # Label Studio annotations (medication)
├── *.csv                      # Raw accelerometer recordings
└── README.md
```

---

## Notebook Structure

### 1. Helper Functions
Reusable signal processing utilities:
- `fourier()` – Single-sided FFT with windowing
- `welch()` – Welch power spectral density estimation
- `lowpass()`, `highpass()`, `bandpass()`, `bandstop()` – 4th-order Butterworth filters via `filtfilt`
- `detrend()` – Removes DC offset by zero-centering

### 2. File Selection & Annotation Overlay
Loads a selected CSV, plots the raw 3-axis data, and overlays the Label Studio ground-truth annotations using `axvspan`.

### 3. Signal Aggregation
The raw X/Y/Z axes are aggregated into a single orientation-independent **Euclidean magnitude**:

```
magnitude = sqrt(accX² + accY² + accZ²) - 1g
```

Subtracting 1 g centres the resting state around zero.

### 4. Per-Activity Signal Analysis & Filtering

Each activity is analysed individually in both the time and frequency domain (FFT before and after filtering):

| Activity | Filter Type | Parameters |
|---|---|---|
| Squatting | Low-pass | Order 4, fc = 2.0 Hz |
| Eating | Low-pass | Order 4, fc = 7.0 Hz |
| Toothbrushing | Band-pass | Order 4, fc = 1.5 – 10.0 Hz |
| Taking Medication | Low-pass | Order 4, fc = 5.0 Hz |

All filters use `filtfilt` (forward-backward, zero-phase) to avoid phase distortion.

### 5. Feature Engineering
For each labelled segment across all files, the following features are extracted and compared:

| Feature | Description |
|---|---|
| `mean` | Mean acceleration magnitude |
| `std` | Standard deviation |
| `range` | Max − Min |
| `energy` | Mean squared signal energy |
| `peaks_per_second` | Rate of local peaks (peak cadence) |
| `dominant_frequency` | Frequency bin with highest periodogram power |

Features are aggregated into a DataFrame and visualised as a grouped bar chart across activities.

---

## Dependencies

Install all required packages via pip:

```bash
pip install numpy pandas scipy matplotlib
```

The notebook uses only standard scientific Python libraries — no additional installs required beyond the above.

---

## Usage

1. Open `filtering.ipynb` in Jupyter.
2. In **Cell 4**, set `selected_file` to the index of the recording you want to visualise.
3. Run all cells sequentially.

> **Note:** If the annotation `.json` files are not found, the notebook will plot the raw signal without label overlays and print a warning.

---

## Notes on Filter Design

- Filter orders are kept at **4** throughout to avoid ringing artefacts that arise with narrow-band, high-order designs.
- The eating activity required a wider low-pass cutoff (7 Hz) than initially expected, because frequency analysis revealed significant harmonic energy up to ~4.5 Hz caused by sharp utensil movements.
- The bandpass for toothbrushing eliminates both the slow postural drift of the wrist (< 1.5 Hz) and high-frequency sensor noise (> 10 Hz).
- FFT plots before and after filtering are provided for every activity to validate the preprocessing effect.
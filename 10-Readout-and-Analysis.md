# Readout and Analysis

## Overview

The readout and analysis subsystem converts raw camera exposures and encoder measurements into scientifically usable data products.

This subsystem is responsible for:

- converting raw `.bin` files into FITS and preview images
- extracting signal intensity measurements
- matching exposures to encoder timestamps
- reconstructing plate angle
- generating intensity-vs-angle plots
- fitting modulation curves
- creating optional visualization products

This is the stage where the raw acquisition data becomes useful for scientific analysis.

---

# Scientific Role

The polarimeter measures how detected intensity changes as the half-wave plate rotates.

The analysis subsystem reconstructs this modulation by:

1. measuring source brightness in each exposure
2. determining the corresponding encoder angle
3. plotting intensity versus angle
4. fitting harmonic models to the modulation

This pipeline allows polarization-related behavior to be studied quantitatively.

---

# Subsystem Location

The subsystem is located in:

```text
ground/readout/
```

Main contents:

```text
readout/
├── continuous-capture.sh
├── process-exposures-batch.py
├── create-plot.py
├── create-animation.py
└── utils/
```

---

# Pipeline Stages

The readout and analysis pipeline is composed of several stages.

---

# Stage 1 — Acquisition Wrapper

## `continuous-capture.sh`

This script acts as a wrapper around the camera acquisition executable.

Responsibilities include:

- launching continuous camera capture
- creating exposure directories
- organizing raw outputs
- handling acquisition timing
- managing logs

Output structure:

```text
exposures-YYYYMMDD-HHMMSS-mmm/
└── raw/
```

This script is normally called automatically through:

```bash
./run-end-to-end.sh
```

rather than manually.

---

# Stage 2 — Batch Processing

## `process-exposures-batch.py`

This script converts raw `.bin` files into processed image products.

Responsibilities include:

- loading raw sensor data
- interpreting Bayer structure
- generating FITS files
- creating preview PNG images
- multiprocessing for faster conversion

---

## Input

```text
raw/*.bin
```

---

## Outputs

```text
processed/
├── fits/
├── color/
└── green/
```

Generated products include:

- FITS files
- RGB preview images
- green-channel analysis images

---

## FITS Files

FITS outputs are used for:

- scientific analysis
- preserving metadata
- timestamp synchronization
- reproducible processing

---

## Preview Images

PNG outputs are primarily intended for:

- quick inspection
- debugging
- visualization
- animation generation

---

# Stage 3 — Plotting and Scientific Analysis

## `create-plot.py`

This is the core scientific analysis script.

Responsibilities include:

- loading FITS exposures
- loading encoder data
- automatically detecting the source ROI
- estimating background intensity
- computing signal metrics
- matching encoder timestamps
- reconstructing angle
- generating plots
- fitting modulation curves

---

# Inputs

The script requires:

```text
processed FITS files
```

and:

```text
encoder_data_*.pkl
```

---

# ROI Detection

The analysis pipeline automatically detects the signal region.

The algorithm:

1. finds the brightest pixel
2. grows a blob around the source
3. creates an ROI bounding region
4. excludes surrounding background regions

This allows the signal to move slightly between exposures while still being tracked.

---

# Background Estimation

Background is estimated as:

```text
full image - (ROI + guard band)
```

This avoids contamination from the source itself.

---

# Signal Metrics

Several intensity metrics are computed for each exposure.

These include:

## One pixel

Peak pixel intensity.

---

## ROI sum

Total integrated brightness inside the ROI.

---

## ROI average

Mean brightness inside the ROI.

---

## ROI median

Median pixel brightness inside the ROI.

---

# Timestamp Matching

Each exposure timestamp is matched to the nearest encoder timestamp.

This determines the encoder count associated with each exposure.

The synchronization process is:

```text
exposure timestamp
        ↓
nearest encoder timestamp
        ↓
encoder count
        ↓
plate angle
```

---

# Angle Reconstruction

Encoder counts are converted into angle using:

```text
angle = ((count / counts_per_rev) % 1) * 2π
```

The value:

```text
counts_per_rev
```

is configured in:

```text
config.yml
```

---

# Folded Angle Plots

Repeated rotations are folded into a single:

```text
0 → 2π
```

cycle.

This allows repeated modulation behavior to be combined into one visualization.

---

# Fourier / Harmonic Fitting

The pipeline optionally fits harmonic models to the folded data.

These fits are used to:

- characterize modulation structure
- estimate polarization-dependent behavior
- compare signal consistency between runs

Fit outputs are written into:

```text
fitlog_*.log
```

---

# Plot Outputs

Plots are written into:

```text
plots/
├── one_pixel/
├── ROI_sum/
├── ROI_average/
└── ROI_median/
```

Typical plots include:

- intensity vs encoder count
- intensity vs folded angle
- fitted modulation curves

---

# ROI Overlay Debugging

Optional ROI debugging outputs can be enabled.

Example:

```bash
python3 create-plot.py \
    --save-roi-overlays \
    exposures-... encoder_data.pkl
```

Outputs:

```text
plots/roi_overlays/
```

These images visualize:

- detected ROI
- background exclusion regions
- source tracking behavior

---

# Stage 4 — Animation Generation

## `create-animation.py`

This script creates GIF animations from:

- processed image sequences
- ROI overlay frames

---

# Typical Uses

Animations are useful for:

- debugging tracking behavior
- visualizing acquisition stability
- observing source drift
- presentations and demonstrations

---

# Example Usage

## Generate color animation

```bash
python3 create-animation.py exposures-...
```

---

## Generate green-channel animation

```bash
python3 create-animation.py exposures-... --green
```

---

## Generate ROI tracking animation

```bash
python3 create-animation.py \
    --input-dir exposures-.../plots/roi_overlays \
    --output exposures-.../roi_tracking.gif
```

---

# Typical Full Workflow

The complete readout pipeline is usually:

```text
raw .bin files
        ↓
process-exposures-batch.py
        ↓
FITS / PNG outputs
        ↓
create-plot.py
        ↓
plots + fit logs
        ↓
create-animation.py (optional)
```

---

# Manual Workflow

The full analysis pipeline can also be run manually.

---

## Step 1 — Process exposures

```bash
python3 process-exposures-batch.py exposures-...
```

---

## Step 2 — Generate plots

```bash
python3 create-plot.py exposures-... encoder_data.pkl
```

---

## Step 3 — Generate optional animations

```bash
python3 create-animation.py exposures-...
```

---

# Integration With the Full Pipeline

The readout subsystem is normally launched automatically through:

```bash
./run-end-to-end.sh
```

or:

```bash
./multi-run.sh
```

This automation handles:

- acquisition
- encoder synchronization
- processing
- plotting
- optional GIF generation

---

# Typical Failure Modes

## No FITS files generated

Possible causes:

- `.bin` files missing
- processing interrupted
- incorrect image dimensions
- Bayer interpretation issue

---

## No plots generated

Possible causes:

- encoder file missing
- timestamp mismatch
- FITS metadata issue
- ROI detection failure

---

## ROI detection unstable

Possible causes:

- faint signal
- noisy background
- hot pixels
- threshold tuning issues
- source motion

---

## Folded plots look incorrect

Possible causes:

- incorrect counts-per-revolution
- encoder wrapping
- synchronization offsets
- corrupted timestamps

---

## Processing is slow

Possible causes:

- large datasets
- limited Raspberry Pi resources
- too many workers
- heavy ROI overlay generation
- GIF generation enabled

---

# Recommended Testing

The repository includes multiple tests for the readout and analysis pipeline.

These include:

- `.bin` → FITS conversion tests
- `.bin` → PNG conversion tests
- batch processing tests
- synthetic sine-fit tests
- animation generation tests
- processed image dimension tests
- end-to-end integration tests

Run tests from:

```bash
ground/test/
```

---

# Best Practices

- Preserve raw `.bin` files until validation completes
- Use process-only mode when debugging analysis
- Verify encoder synchronization before scientific interpretation
- Use ROI overlays when tuning detection behavior
- Archive fit logs with processed data
- Avoid deleting intermediate outputs too early

---

# Related Pages

- [[05-Running-an-Observation]]
- [[06-Single-Run-Workflow]]
- [[07-Multi-Run-Campaigns]]
- [[08-Camera-Subsystem]]
- [[09-Motor-and-Encoder-Subsystem]]
- [[11-Testing]]
- [[12-Output-Data-Products]]

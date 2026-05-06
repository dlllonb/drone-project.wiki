# Output Data Products

## Overview

The polarimeter pipeline generates multiple output products during acquisition, processing, and analysis.

These outputs are designed to support:

- scientific analysis
- debugging
- reproducibility
- visualization
- archival storage

The pipeline intentionally preserves intermediate products so that:

- processing can be rerun
- failures can be debugged
- scientific analysis can be reproduced later

---

# Output Hierarchy

A typical observing run produces a directory of the form:

```text
exposures-YYYYMMDD-HHMMSS-mmm_PID/
```

Example:

```text
exposures-20260504-180238-610_304242/
```

This directory contains all outputs associated with a single run.

---

# Typical Output Structure

```text
exposures-.../
├── raw/
├── processed/
│   ├── fits/
│   ├── color/
│   └── green/
├── plots/
│   ├── one_pixel/
│   ├── ROI_sum/
│   ├── ROI_average/
│   ├── ROI_median/
│   └── roi_overlays/
├── encoder_data_*.pkl
├── camera.log
├── motor.log
├── run_config.log
├── run_command.log
└── optional GIF outputs
```

---

# Raw Camera Outputs

## Location

```text
raw/
```

---

# Raw `.bin` Files

## Description

These files contain the direct raw sensor output from the camera.

Example:

```text
exposure-20260504-220245-473.bin
```

---

## Characteristics

Raw files are:

- unprocessed
- high-speed
- compact
- directly written by the camera subsystem

These files are not immediately human-readable image formats.

---

## Purpose

Raw files are preserved because they:

- provide the original acquisition data
- allow processing to be rerun later
- support debugging
- preserve scientific reproducibility

---

## Scientific Importance

The `.bin` files are the authoritative source data for the observing run.

All downstream products ultimately derive from these files.

---

# Processed Image Products

## Location

```text
processed/
```

---

# FITS Outputs

## Location

```text
processed/fits/
```

---

## Description

Each raw exposure can be converted into a FITS file.

Example:

```text
exposure-20260504-220245-473.fits
```

---

## Purpose

FITS files are intended for:

- scientific analysis
- metadata preservation
- astronomy software compatibility
- reproducible processing

---

## Typical Contents

A FITS file contains:

- image data
- timestamps
- exposure information
- processing metadata

---

## Why FITS Is Important

FITS is the standard scientific image format in astronomy.

Using FITS allows:

- interoperability with astronomy tools
- standardized metadata handling
- future re-analysis

---

# Color Preview Images

## Location

```text
processed/color/
```

---

## Description

RGB PNG preview images generated from the Bayer camera data.

Example:

```text
exposure-20260504-220245-473_color.png
```

---

## Purpose

Color previews are useful for:

- quick inspection
- debugging
- visualization
- presentations
- animation generation

---

## Notes

These images are not the primary scientific products.

They are primarily intended for human inspection.

---

# Green-Channel Images

## Location

```text
processed/green/
```

---

## Description

Single-channel PNG images extracted from the green Bayer channels.

Example:

```text
exposure-20260504-220245-473_green.png
```

---

## Scientific Role

The green channel is often used because:

- it contains two Bayer samples per pixel block
- it typically has better signal characteristics
- it may provide more stable intensity measurements

---

## Usage

These images are frequently used for:

- ROI analysis
- source detection
- visualization
- animation generation

---

# Encoder Data Products

## File

```text
encoder_data_*.pkl
```

---

## Description

This file contains timestamped encoder measurements recorded during acquisition.

Example:

```text
encoder_data_20260504_180254.pkl
```

---

## Purpose

The encoder file is used to:

- reconstruct plate angle
- synchronize exposures to encoder counts
- generate intensity-vs-angle plots

---

## Typical Contents

The file typically contains:

- encoder counts
- timestamps
- measurement arrays

---

## Scientific Importance

Without valid encoder data:

- rotation angle cannot be reconstructed
- modulation curves cannot be generated
- polarization analysis is not possible

This is one of the most important output products in the pipeline.

---

# Plot Outputs

## Location

```text
plots/
```

---

# Plot Categories

Plots are grouped by intensity metric.

Typical structure:

```text
plots/
├── one_pixel/
├── ROI_sum/
├── ROI_average/
└── ROI_median/
```

---

# One Pixel Plots

## Description

Plots using the brightest detected pixel.

These plots are useful for:

- quick diagnostics
- peak signal tracking
- debugging

---

# ROI Sum Plots

## Description

Plots using the integrated signal inside the ROI.

These are often among the most scientifically useful outputs.

---

# ROI Average Plots

## Description

Plots using the mean signal inside the ROI.

Useful for:

- normalized comparisons
- stability analysis
- background robustness

---

# ROI Median Plots

## Description

Plots using the median signal inside the ROI.

Useful because:

- medians are robust against outliers
- hot pixels affect the result less strongly

---

# Plot Types

Each metric usually generates:

## Intensity vs Encoder Count

Example:

```text
*_vs_encoder.png
```

---

## Intensity vs Folded Angle

Example:

```text
*_vs_angle.png
```

These plots fold repeated rotations into:

```text
0 → 2π
```

---

# Fit Logs

## Location

```text
plots/fitlog_*.log
```

---

## Description

Fit logs contain:

- harmonic fit results
- fit parameters
- residual information
- fitting diagnostics

---

## Purpose

Fit logs are useful for:

- scientific interpretation
- debugging fitting behavior
- comparing runs
- reproducibility

---

# ROI Overlay Outputs

## Location

```text
plots/roi_overlays/
```

---

## Description

Debugging images showing:

- detected ROI
- exclusion regions
- source tracking

---

## Purpose

These overlays are extremely useful for:

- debugging ROI behavior
- validating source detection
- checking background masking
- presentations

---

# Animation Outputs

## Description

Optional GIF animations can be generated from:

- processed image sequences
- ROI overlays

---

## Typical Outputs

Examples:

```text
color_animation.gif
green_animation.gif
roi_tracking.gif
```

---

## Purpose

Animations are useful for:

- visual diagnostics
- observing source motion
- debugging tracking stability
- demonstrating pipeline behavior

---

# Logging Outputs

## Camera Log

```text
camera.log
```

Contains:

- acquisition output
- SDK messages
- capture diagnostics
- exposure errors

---

## Motor Log

```text
motor.log
```

Contains:

- motor control output
- encoder logging information
- hardware status messages

---

# Configuration Logs

## Run Config Log

```text
run_config.log
```

Contains:

- resolved configuration values
- acquisition settings
- processing settings

---

## Run Command Log

```text
run_command.log
```

Contains:

- full invocation command
- CLI overrides
- execution parameters

---

# Reproducibility Features

The pipeline intentionally stores:

- raw data
- processed data
- configuration
- logs
- command invocations

This supports:

- scientific reproducibility
- debugging
- rerunning analysis
- validating previous runs

---

# Multi-Run Campaign Outputs

Campaigns create a higher-level directory structure.

Example:

```text
campaign-YYYYMMDD-HHMMSS/
├── run_001/
├── run_002/
├── run_003/
└── campaign.log
```

Each run contains its own independent exposure directory.

---

# Output Size Considerations

Some outputs can become very large.

Especially:

- raw `.bin` files
- FITS files
- GIF animations
- ROI overlays

Long observing campaigns may consume substantial disk space.

---

# Cleanup Behavior

The pipeline optionally supports cleanup of large intermediate products.

Controlled via:

```yaml
cleanup_after_processing
```

in:

```text
config.yml
```

---

# Recommended Archival Strategy

For long-term scientific preservation it is recommended to retain:

- raw `.bin` files
- encoder `.pkl`
- FITS outputs
- fit logs
- configuration logs

Preview images and animations can often be regenerated later.

---

# Git Repository Considerations

Large generated outputs should generally NOT be committed to Git.

Recommended exclusions include:

- raw exposures
- FITS products
- GIFs
- campaign outputs
- ROI overlays

These should instead be:

- archived externally
- stored on large-capacity media
- regenerated when needed

---

# Typical Scientific Workflow

A standard scientific workflow is:

```text
raw .bin acquisition
        ↓
FITS conversion
        ↓
encoder synchronization
        ↓
ROI extraction
        ↓
intensity-vs-angle plots
        ↓
harmonic fitting
        ↓
scientific interpretation
```

---

# Most Scientifically Important Outputs

The most scientifically important products are generally:

1. raw `.bin` exposures
2. encoder `.pkl`
3. FITS files
4. folded angle plots
5. fit logs

These outputs contain the core information required for later analysis.

---

# Related Pages

- [[05-Running-an-Observation]]
- [[06-Single-Run-Workflow]]
- [[07-Multi-Run-Campaigns]]
- [[08-Camera-Subsystem]]
- [[09-Motor-and-Encoder-Subsystem]]
- [[10-Readout-and-Analysis]]
- [[11-Testing]]

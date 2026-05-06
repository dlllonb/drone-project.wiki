# Single-Run Workflow

## Overview

This page describes the standard workflow for performing a single observation run using the drone polarimeter ground pipeline.

A single-run workflow is typically used for:

- instrument testing
- debugging
- calibration runs
- short observations
- validating configuration changes
- collecting one standalone dataset

The recommended entry point is:

```bash
./run-end-to-end.sh
```

which automates acquisition, processing, and output organization.

---

# What Happens During a Single Run

A standard single-run observation proceeds as:

```text
1. Load configuration
2. Start motor + encoder logger
3. Start camera acquisition
4. Save raw exposures
5. Stop acquisition cleanly
6. Save encoder measurements
7. Process raw data
8. Generate plots and outputs
```

---

# Recommended Full-Pipeline Usage

## Basic command

From the `ground/` directory:

```bash
./run-end-to-end.sh --config config.yml
```

This executes the complete acquisition and processing pipeline.

---

# Runtime Stages

During execution, the script typically reports stages such as:

```text
Stage 1/4: Starting motor logger
Stage 2/4: Starting camera capture
Stage 3/4: Locating encoder pkl
Stage 4/4: Processing .bin -> outputs
```

---

# Acquisition Phase

## Motor and encoder startup

The pipeline first launches:

```text
motor/motor-spin-logger.py
```

which:

- enables the motor
- starts motor rotation
- records encoder measurements
- timestamps encoder counts

Encoder data is later saved into:

```text
encoder_data_*.pkl
```

---

## Camera acquisition startup

The pipeline then launches:

```text
readout/continuous-capture.sh
```

which wraps:

```text
camera/capture-continuous.out
```

The camera begins continuously saving raw exposures.

---

# Exposure Directory Creation

Each run automatically creates a timestamped output directory:

```text
exposures-YYYYMMDD-HHMMSS-mmm_PID/
```

Example:

```text
exposures-20260504-180238-610_304242/
```

This ensures:

- runs do not overwrite each other
- outputs remain reproducible
- datasets remain self-contained

---

# Raw Data Collection

Raw exposures are written into:

```text
raw/
```

Example:

```text
raw/
├── exposure-20260504-220245-473.bin
├── exposure-20260504-220246-059.bin
└── exposure-20260504-220246-641.bin
```

These `.bin` files contain direct camera sensor output.

---

# Automatic Run Shutdown

The pipeline can automatically stop after a configured duration.

Typical runtime output:

```text
[INFO] Auto-stop enabled: will stop camera after 8.0s
```

When the timer expires:

```text
Stopping capture...
Camera closed. Exiting.
```

The pipeline then:

- stops motor logging
- finalizes encoder output
- begins processing

---

# Encoder Data Handling

After acquisition:

```text
encoder_data_*.pkl
```

is automatically moved into the exposure directory.

Example:

```text
exposures-.../
└── encoder_data_20260504_180254.pkl
```

This keeps acquisition data grouped together.

---

# Processing Phase

After acquisition completes, the pipeline automatically launches:

```text
process-exposures-batch.py
```

This converts raw `.bin` files into:

- FITS files
- color PNG previews
- green-channel PNG previews

---

## Processed output structure

```text
processed/
├── fits/
├── color/
└── green/
```

---

# Plot Generation

The final analysis stage runs:

```text
create-plot.py
```

This stage:

- loads FITS files
- loads encoder measurements
- matches timestamps
- extracts ROI intensity metrics
- converts counts into angle
- generates analysis plots

---

# Plot Outputs

Plots are written into:

```text
plots/
```

Typical outputs include:

```text
plots/
├── one_pixel/
├── ROI_sum/
├── ROI_average/
├── ROI_median/
└── roi_overlays/
```

Each metric may generate:

- intensity vs encoder count
- intensity vs angle
- folded-angle plots
- fit logs

---

# Example Final Output Structure

A completed single run typically looks like:

```text
exposures-.../
├── raw/
├── processed/
│   ├── fits/
│   ├── color/
│   └── green/
├── plots/
├── encoder_data_*.pkl
├── camera.log
├── motor.log
├── run_config.log
└── run_command.log
```

---

# Logs and Reproducibility

Each run automatically saves:

## `camera.log`

Contains:

- camera runtime output
- capture errors
- acquisition diagnostics

---

## `motor.log`

Contains:

- encoder output
- motor status messages
- encoder timing information

---

## `run_config.log`

Stores the fully resolved runtime configuration.

This is important because:

- CLI overrides may differ from `config.yml`
- acquisition settings may change between runs
- results must remain reproducible

---

## `run_command.log`

Stores the exact command invocation used for the run.

---

# Single-Run Modes

`run-end-to-end.sh` supports multiple modes.

---

## Full mode (default)

Acquire and process:

```bash
./run-end-to-end.sh --mode full
```

or simply:

```bash
./run-end-to-end.sh
```

---

## Acquire-only mode

Collect data without processing:

```bash
./run-end-to-end.sh --mode acquire-only
```

Useful for:

- field acquisition
- long observing sessions
- deferred processing
- debugging acquisition separately from analysis

---

## Process-only mode

Reprocess existing data:

```bash
./run-end-to-end.sh \
    --mode process-only \
    --exposure-dir exposures-...
```

Useful when:

- processing settings change
- plotting code changes
- acquisition already completed
- analysis previously failed

---

# Common Single-Run Overrides

## Override acquisition duration

```bash
./run-end-to-end.sh --duration-s 60
```

---

## Override exposure time

```bash
./run-end-to-end.sh --exposure-time 0.01
```

---

## Enable ROI overlay generation

```bash
./run-end-to-end.sh --save-roi-overlays 1
```

---

## Enable ROI GIF generation

```bash
./run-end-to-end.sh --make-roi-gif 1
```

---

## Use a different config file

```bash
./run-end-to-end.sh --config alternate-config.yml
```

---

# Monitoring During a Run

Useful things to monitor:

- exposure directory growth
- encoder counts changing
- disk space usage
- camera errors
- processing runtime

---

## Watching exposures appear live

```bash
watch ls exposures-.../raw | tail
```

---

# Verifying Successful Completion

After the run completes, verify:

- `.bin` files exist
- FITS files were generated
- plots exist
- encoder `.pkl` exists
- logs contain no critical errors

---

# Common Failure Modes

## No `.bin` files created

Possible causes:

- camera connection issue
- SDK issue
- failed camera initialization

---

## Encoder file missing

Possible causes:

- encoder logger failed
- interrupted shutdown
- serial connection issue

---

## No plots generated

Possible causes:

- missing encoder file
- no FITS outputs
- timestamp mismatch

---

## Very noisy or empty plots

Possible causes:

- source not visible
- incorrect ROI detection
- motor/encoder synchronization issues
- incorrect counts-per-revolution

---

# Recommended Practices

For reliable operation:

- always use timestamped output folders
- avoid manually modifying exposure directories
- archive successful runs after validation
- keep raw `.bin` files until processing is verified
- save config snapshots with all runs

---

# Related Pages

- [[05-Running-an-Observation]]
- [[07-Multi-Run-Campaigns]]
- [[08-Data-Products-and-Output-Structure]]
- [[09-Processing-and-Plotting]]
- [[10-Testing-and-Validation]]

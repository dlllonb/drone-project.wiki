# Multi-Run Campaigns

## Overview

Multi-run campaigns are used when several observations should be collected under the same observing setup.

The campaign workflow is managed by:

```bash
./multi-run.sh
```

This script repeatedly calls:

```bash
./run-end-to-end.sh
```

and organizes each run into a numbered campaign folder.

Campaigns are useful for:

- repeated measurements
- stability tests
- calibration sequences
- comparing runs under the same setup
- collecting larger datasets
- separating acquisition from later processing

---

# Basic Campaign Command

From the `ground/` directory:

```bash
./multi-run.sh 5 60
```

This runs:

- `5` total runs
- `60` seconds per run
- default mode: `full`

Each run is acquired and processed before the next run begins.

---

# Campaign Output Structure

A campaign creates a parent directory such as:

```text
campaign-YYYYMMDD-HHMMSS/
```

Inside the campaign folder, each run is stored separately:

```text
campaign-YYYYMMDD-HHMMSS/
├── campaign.log
├── run_001/
│   └── exposures-.../
├── run_002/
│   └── exposures-.../
└── run_003/
    └── exposures-.../
```

This structure keeps related runs grouped together while preserving each individual run's outputs.

---

# Why Use Campaign Mode?

Campaign mode is preferred when the same experiment should be repeated multiple times.

Examples:

- collecting multiple polarization cycles
- testing repeatability
- measuring stability over time
- comparing background conditions
- collecting multiple calibration datasets
- running acquisition unattended for a longer period

---

# Script Responsibilities

`multi-run.sh` is responsible for:

- parsing campaign-level arguments
- creating the campaign directory
- creating numbered run directories
- calling `run-end-to-end.sh` for each run
- forwarding configuration overrides
- supporting acquisition-only campaigns
- supporting process-only campaign reprocessing
- writing `campaign.log`

It does not directly control the camera, motor, encoder, or plotting code. Those tasks are delegated to `run-end-to-end.sh`.

---

# Campaign Modes

`multi-run.sh` supports the same high-level modes as `run-end-to-end.sh`.

---

## Full Mode

Full mode acquires and processes each run before moving to the next run.

```bash
./multi-run.sh 3 60 --mode full
```

This performs:

```text
run_001: acquire -> process -> plot
run_002: acquire -> process -> plot
run_003: acquire -> process -> plot
```

This is useful when immediate processed outputs are desired.

---

## Acquire-Only Mode

Acquire-only mode collects raw data and encoder data but does not process each run immediately.

```bash
./multi-run.sh 5 60 --mode acquire-only
```

This performs:

```text
run_001: acquire only
run_002: acquire only
run_003: acquire only
run_004: acquire only
run_005: acquire only
```

Acquire-only mode is useful when:

- acquisition reliability is the priority
- processing should be deferred
- the Raspberry Pi should avoid heavy computation during collection
- data will be processed later on another machine

---

## Process-Only Mode

Process-only mode processes an existing campaign directory.

```bash
./multi-run.sh \
    --mode process-only \
    --campaign-dir ./campaign-YYYYMMDD-HHMMSS
```

This searches for numbered run directories and processes each existing exposure folder.

This is useful when:

- data was acquired earlier
- plotting code has changed
- processing failed and should be rerun
- different analysis settings should be applied

---

# Choosing a Campaign Directory

If no campaign directory is supplied, `multi-run.sh` creates one automatically:

```text
campaign-YYYYMMDD-HHMMSS/
```

A custom campaign directory can also be provided:

```bash
./multi-run.sh 3 60 --campaign-dir ./my-campaign
```

This is useful for:

- naming calibration sessions
- grouping data by date or target
- keeping test runs separate from science runs

---

# Passing Configuration Options

Campaign-level arguments control the number of runs, duration, mode, and campaign directory.

Processing/acquisition configuration options can be forwarded to `run-end-to-end.sh`.

Example:

```bash
./multi-run.sh 3 60 --mode full --config config.yml
```

Example with additional overrides:

```bash
./multi-run.sh 3 60 --mode full \
    --config config.yml \
    --make-green 1 \
    --cleanup-after-processing 0
```

If using an explicit separator, arguments after `--` are passed to the underlying run script:

```bash
./multi-run.sh 3 60 --mode full -- \
    --config config.yml \
    --save-roi-overlays 1 \
    --make-roi-gif 1
```

---

# Example Campaign Workflows

## Short validation campaign

```bash
./multi-run.sh 2 10 --mode full
```

Use this for quick validation after code or hardware changes.

---

## Longer acquisition campaign

```bash
./multi-run.sh 10 60 --mode acquire-only
```

Use this when collecting data first and processing later.

---

## Campaign with ROI overlays

```bash
./multi-run.sh 3 30 --mode full \
    --save-roi-overlays 1
```

Useful when debugging ROI tracking behavior.

---

## Process an existing campaign

```bash
./multi-run.sh \
    --mode process-only \
    --campaign-dir ./campaign-20260504-180309
```

---

# Campaign Logging

Each campaign writes:

```text
campaign.log
```

This file records:

- campaign start time
- mode
- campaign directory
- run count
- duration per run
- forwarded arguments

This helps document how the campaign was launched.

---

# Per-Run Logging

Each run inside the campaign still contains its own logs:

```text
run_001/exposures-.../
├── camera.log
├── motor.log
├── run_config.log
└── run_command.log
```

This means campaign-level metadata and run-level metadata are both preserved.

---

# Recommended Campaign Strategy

For real observing sessions, the safest workflow is often:

```bash
./multi-run.sh N DURATION --mode acquire-only
```

followed later by:

```bash
./multi-run.sh --mode process-only --campaign-dir ./campaign-...
```

This separates data collection from analysis and reduces the chance that slow processing interferes with acquisition.

---

# Verifying a Campaign

After a campaign completes, check that each run contains:

- an exposure directory
- raw `.bin` files
- encoder `.pkl` file
- camera log
- motor log

For full-mode or process-only campaigns, also check:

- FITS files
- plots
- fit logs
- optional GIFs

---

# Common Failure Modes

## A run has no `.bin` files

Possible causes:

- camera failed to initialize
- exposure duration was too short
- camera process exited early
- hardware was not ready

---

## A run has no encoder file

Possible causes:

- encoder logger failed
- motor process did not exit cleanly
- serial device issue
- encoder hardware not powered

---

## Process-only skips a run

Possible causes:

- no `exposures-*` directory inside `run_###`
- run directory structure was modified manually
- acquisition failed before folder creation

---

## Campaign uses too much disk space

Possible causes:

- raw `.bin` files are preserved
- FITS files are preserved
- ROI overlays are enabled
- GIFs are generated

Consider using cleanup options only after confirming the data has been validated.

---

# Best Practices

- Use campaign mode for repeated science or calibration runs
- Use acquire-only mode for long observing sessions
- Process later if Raspberry Pi performance is limited
- Keep campaign folders intact
- Avoid manually moving files out of run directories
- Archive successful campaigns after validation
- Keep `campaign.log` with the campaign data

---

# Related Pages

- [[05-Running-an-Observation]]
- [[06-Single-Run-Workflow]]
- [[08-Camera-Subsystem]]
- [[09-Motor-and-Encoder-Subsystem]]
- [[10-Readout-and-Analysis]]
- [[11-Testing]]
- [[12-Output-Data-Products]]

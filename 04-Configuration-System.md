# Configuration System

## Overview

The drone polarimeter ground pipeline uses a layered configuration system so that routine observing parameters can be stored in a file, while temporary changes can still be supplied from the command line.

The configuration system is built around two files:

```text
config.yml
load-config.py
```

The resolved configuration is consumed by the main operational scripts:

```text
run-end-to-end.sh
multi-run.sh
```

This design gives the project a convenient user interface while preserving reproducibility for each observing run.

---

## Design Goals

The configuration system was designed to support four main goals:

1. Keep common defaults in one place
2. Allow quick command-line overrides
3. Record the exact settings used for each run
4. Share the same interface across acquisition, processing, plotting, and campaigns

This is important because the pipeline combines several different kinds of code: Bash scripts, Python scripts, C/C++ camera code, and C encoder logging code.

---

## Configuration Flow

The configuration flow is:

```text
config.yml
    |
    v
load-config.py
    |
    v
resolved shell environment variables
    |
    v
run-end-to-end.sh / multi-run.sh
    |
    v
camera, motor, encoder, processing, plotting
```

The shell scripts do not parse YAML directly. Instead, they call `load-config.py`, which prints shell-compatible environment assignments.

A simplified version of the pattern is:

```bash
eval "$(python3 load-config.py --config config.yml)"
```

After this step, values such as exposure time, gain, spin rate, processing options, and plotting options are available as shell variables.

---

## `config.yml`

`config.yml` stores default values for the full pipeline.

It is intended for stable, normal operating defaults rather than one-off experiments.

The file is organized into sections:

```yaml
acquisition:
  ...

motor:
  ...

processing:
  ...

plotting:
  ...
```

---

## Acquisition Settings

The `acquisition` section controls camera timing and acquisition duration.

Example:

```yaml
acquisition:
  exposure_time_s: 0.001
  gain: 100
  interval_s: 0.001
  duration_s: 360
```

| Setting | Meaning |
|---|---|
| `exposure_time_s` | Camera exposure time in seconds |
| `gain` | Camera gain value |
| `interval_s` | Delay between completed exposures |
| `duration_s` | Total acquisition duration in seconds |

If `duration_s` is set to `0`, acquisition uses manual-stop behavior. If it is positive, the acquisition script stops automatically after the requested duration.

---

## Motor Settings

The `motor` section controls motor-related defaults.

Example:

```yaml
motor:
  base_path: "/home/declan/drone-project/ground/"
  spin_rate: 250
```

| Setting | Meaning |
|---|---|
| `base_path` | Base path to the ground pipeline directory |
| `spin_rate` | Requested motor spin rate |

The physical interpretation of `spin_rate` depends on the motor controller and hardware setup.

---

## Processing Settings

The `processing` section controls raw `.bin` conversion and output generation.

Example:

```yaml
processing:
  jobs: 0
  make_fits: true
  make_color: false
  make_green: false
  quiet: false
  cleanup_after_processing: true
```

| Setting | Meaning |
|---|---|
| `jobs` | Number of worker processes for batch processing |
| `make_fits` | Generate FITS files |
| `make_color` | Generate RGB PNG preview images |
| `make_green` | Generate green-channel PNG preview images |
| `quiet` | Reduce processing output |
| `cleanup_after_processing` | Delete large intermediate products after processing |

A value of `jobs: 0` means the processing script chooses a worker count automatically.

### Cleanup warning

`cleanup_after_processing` can delete raw or processed intermediate products after a run. This is useful for saving disk space, but it should be disabled when debugging or when raw data must be preserved.

---

## Plotting Settings

The `plotting` section controls analysis and visualization behavior.

Example:

```yaml
plotting:
  counts_per_rev: 2400
  debug: false
  time_offset_hours: null
  save_roi_overlays: false
  make_roi_gif: false
```

| Setting | Meaning |
|---|---|
| `counts_per_rev` | Encoder counts corresponding to one full revolution |
| `debug` | Enable extra plotting/debug output |
| `time_offset_hours` | Manual time offset applied during timestamp matching |
| `save_roi_overlays` | Save ROI overlay frames |
| `make_roi_gif` | Create an ROI tracking GIF from overlay frames |

`counts_per_rev` is especially important because it controls how encoder counts are folded into plate angle.

---

## `load-config.py`

`load-config.py` is the bridge between YAML configuration and the shell-based pipeline.

Its responsibilities are:

- read `config.yml`
- apply command-line overrides
- emit shell-safe environment variables
- optionally print the resolved configuration for logs

The high-level scripts use the emitted environment variables to configure camera acquisition, motor control, processing, plotting, and cleanup behavior.

---

## Command-Line Overrides

Most configuration values can be overridden from the command line without editing `config.yml`.

Example:

```bash
./run-end-to-end.sh --duration-s 60
```

This overrides the configured acquisition duration for that run only.

Another example:

```bash
./run-end-to-end.sh \
  --exposure-time 0.005 \
  --gain 150 \
  --duration-s 120
```

This temporarily changes camera settings and run duration without modifying the defaults.

---

## Configuration Precedence

The precedence order is:

```text
command-line overrides
        override
config.yml defaults
```

This means `config.yml` provides the baseline, but user-supplied arguments control the current run.

---

## Common Override Examples

### Change acquisition duration

```bash
./run-end-to-end.sh --duration-s 60
```

### Change motor spin rate

```bash
./run-end-to-end.sh --spin-rate 300
```

### Enable green PNG preview output

```bash
./run-end-to-end.sh --make-green 1
```

### Disable cleanup after processing

```bash
./run-end-to-end.sh --cleanup-after-processing 0
```

### Enable ROI overlays and GIF generation

```bash
./run-end-to-end.sh \
  --save-roi-overlays 1 \
  --make-roi-gif 1
```

---

## Configuration in `run-end-to-end.sh`

`run-end-to-end.sh` is the main consumer of the resolved configuration.

It uses configuration values to decide:

- how long acquisition should run
- what exposure time and gain to use
- what motor spin rate to request
- whether to generate FITS files
- whether to generate PNG previews
- how many processing workers to use
- how to convert encoder counts into angle
- whether to create ROI overlays or GIFs
- whether to clean up large intermediate products

---

## Configuration in `multi-run.sh`

`multi-run.sh` wraps `run-end-to-end.sh` and runs it repeatedly.

A typical campaign command is:

```bash
./multi-run.sh 5 60 --mode full --config config.yml
```

Here:

- `5` is the number of runs
- `60` is the duration per run in seconds
- `--mode full` means acquire and process each run
- `--config config.yml` selects the config file

Additional configuration overrides can also be passed to the campaign command:

```bash
./multi-run.sh 3 30 --mode full \
  --config config.yml \
  --make-green 1 \
  --cleanup-after-processing 0
```

---

## Acquire-Only and Process-Only Behavior

The same configuration system supports multiple workflow modes.

---

### Acquire-only mode

```bash
./run-end-to-end.sh --mode acquire-only
```

In acquire-only mode, the most important settings are:

- exposure time
- gain
- interval
- duration
- motor spin rate

Processing and plotting options are not used until data is processed later.

---

### Process-only mode

```bash
./run-end-to-end.sh \
  --mode process-only \
  --exposure-dir exposures-...
```

In process-only mode, acquisition settings are ignored. The important settings are:

- FITS generation
- preview generation
- processing worker count
- counts per revolution
- ROI overlay settings
- GIF settings
- cleanup behavior

---

## Runtime Logging

Each acquisition run records configuration and command metadata in the output directory.

Typical files include:

```text
run_config.log
run_command.log
process_config.log
process_command.log
```

These files allow later inspection of exactly how a run was produced.

---

## `run_config.log`

This file stores the resolved configuration for an acquisition run.

It is useful for:

- reproducibility
- debugging
- comparing runs
- confirming CLI overrides were applied correctly

---

## `run_command.log`

This file stores the command used to launch the run.

It is useful when trying to repeat or understand a specific dataset.

---

## `process_config.log` and `process_command.log`

These appear when processing existing data in process-only workflows.

They document how previously acquired data was processed or reprocessed.

---

## Recommended Practices

### Keep stable defaults in `config.yml`

Use `config.yml` for settings that represent the normal operating state of the instrument.

Good examples:

- default exposure time
- default gain
- default motor spin rate
- default counts per revolution

---

### Use CLI overrides for experiments

Use command-line overrides for temporary changes.

Good examples:

- testing a shorter duration
- enabling ROI overlays for one run
- disabling cleanup during debugging
- trying a different motor speed

---

### Preserve raw data during debugging

When debugging, run with:

```bash
./run-end-to-end.sh --cleanup-after-processing 0
```

This keeps raw and processed intermediate files available for inspection.

---

### Avoid changing defaults mid-campaign

For campaign runs, it is better to keep defaults stable and use explicit overrides. This makes runs easier to compare.

---

## Common Configuration Problems

### YAML syntax error

Symptoms:

- configuration fails to load
- shell variables are missing
- pipeline exits before acquisition

Common causes:

- indentation mistakes
- missing colons
- invalid boolean values

---

### Override not applied

Check:

- argument spelling
- whether the option is supported by `load-config.py`
- whether the argument was passed to the correct script
- whether `multi-run.sh` forwarded the argument correctly

---

### Wrong folded angle behavior

If angle plots look incorrect, check:

```text
counts_per_rev
```

This value must match the encoder and mechanical rotation assumptions.

---

### Missing output products

Check settings such as:

```text
make_fits
make_color
make_green
cleanup_after_processing
```

A product may be missing because it was disabled or cleaned up.

---

## Example Full Configuration

A representative configuration looks like:

```yaml
acquisition:
  exposure_time_s: 0.001
  gain: 100
  interval_s: 0.001
  duration_s: 360

motor:
  base_path: "/home/declan/drone-project/ground/"
  spin_rate: 250

processing:
  jobs: 0
  make_fits: true
  make_color: false
  make_green: false
  quiet: false
  cleanup_after_processing: true

plotting:
  counts_per_rev: 2400
  debug: false
  time_offset_hours: null
  save_roi_overlays: false
  make_roi_gif: false
```

---

## Recommended Next Reading

Continue with:

- [[05-Running-an-Observation]]
- [[06-Single-Run-Workflow]]
- [[07-Multi-Run-Campaigns]]
- [[12-Output-Data-Products]]

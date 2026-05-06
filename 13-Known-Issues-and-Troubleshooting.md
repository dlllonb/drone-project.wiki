

# Known Issues and Troubleshooting

## Overview

This page documents common operational issues, known limitations, and troubleshooting strategies for the drone polarimeter ground pipeline.

The system combines:

- Raspberry Pi hardware
- camera acquisition software
- motor and encoder control
- multiprocessing image conversion
- timestamp synchronization
- automated scientific analysis

Because the pipeline spans both hardware and software, failures can originate from many different layers of the system.

This page is intended to help operators:

- diagnose failures quickly
- identify likely causes
- distinguish expected behavior from true errors
- recover from interrupted runs

---

# General Troubleshooting Strategy

When diagnosing failures, it is usually easiest to work backward through the pipeline:

```text
Plots
  ↓
Processed FITS / PNG outputs
  ↓
Raw .bin files
  ↓
Camera acquisition
  ↓
Motor + encoder logging
  ↓
Hardware connectivity
```

For example:

- if plots are missing, verify FITS files exist
- if FITS files are missing, verify raw `.bin` files exist
- if `.bin` files are missing, verify camera acquisition succeeded

This layered approach is often faster than debugging the full pipeline at once.

---

# Acquisition Issues

## No `.bin` Files Are Produced

### Symptoms

- exposure directory exists but `raw/` is empty
- camera logs contain no successful saves
- acquisition appears to run but produces no frames

### Possible Causes

- camera disconnected
- camera SDK issue
- acquisition terminated too early
- exposure interval too aggressive
- permissions issue
- camera initialization failure

### Recommended Checks

Verify:

```bash
make
```

completed successfully.

Then test camera acquisition directly:

```bash
cd ground/camera
./capture-continuous.out
```

Also verify:

- the camera is physically connected
- the SDK libraries are installed correctly
- acquisition duration is long enough to produce frames

---

## Camera Acquisition Continues Forever

### Symptoms

- acquisition never stops automatically
- exposure files continue indefinitely
- `run-end-to-end.sh` never exits

### Possible Causes

- missing or invalid `duration_s`
- auto-stop timer failure
- incorrect signal handling
- manual acquisition mode unintentionally enabled

### Notes

This behavior occurred during development while testing the integration suite.

The current implementation uses:

```text
SIGINT → graceful shutdown
```

to stop acquisition cleanly.

---

## Exposure Failures During Continuous Capture

### Symptoms

Console output contains:

```text
Exposure failed, skipping frame
```

### Notes

Occasional skipped frames may occur during high-rate acquisition and are not necessarily fatal.

However, frequent failures may indicate:

- USB bandwidth limitations
- unstable camera communication
- exposure interval too short
- Raspberry Pi resource limitations

---

# Motor and Encoder Issues

## Motor Spins but Encoder Counts Do Not Change

### Symptoms

- motor visibly rotates
- encoder count remains constant
- plots appear flat or invalid

### Possible Causes

- encoder disconnected
- encoder not powered
- shaft coupling issue
- serial interface issue
- encoder register misconfiguration

### Recommended Checks

Run:

```bash
python3 motor/motor-spin-logger.py
```

and verify counts increase continuously.

Also verify:

- encoder USB interface is connected
- encoder power switch is enabled
- motor shaft is physically coupled to encoder

---

## Encoder File Is Missing

### Symptoms

- acquisition completes
- no `encoder_data_*.pkl` file exists

### Possible Causes

- encoder logger crashed
- interrupted shutdown
- serial device unavailable
- permission issue

### Recommended Checks

Check:

```bash
ls encoder_data_*.pkl
```

in the repository root.

Also inspect:

```text
motor.log
```

for subprocess or serial communication failures.

---

## Encoder Count Wrapping

### Historical Behavior

Earlier versions of the encoder configuration used modulo-wrapping counts.

Example:

```text
399 → 0
```

This complicated downstream analysis because plots had to account for count wrapping.

### Current Behavior

The encoder is now configured for:

```text
continuous increasing counts
```

which simplifies synchronization and plotting.

### Notes

If wrapping behavior returns unexpectedly:

- verify encoder register configuration
- verify firmware/setup state
- inspect low-level encoder configuration code

---

## `pigpiod` Issues

### Symptoms

- motor scripts fail immediately
- GPIO-related commands fail
- motor does not respond

### Recommended Checks

Verify daemon status:

```bash
sudo systemctl status pigpiod
```

or start manually:

```bash
sudo pigpiod
```

---

# Processing Issues

## FITS Files Are Missing

### Symptoms

- `.bin` files exist
- `processed/fits/` is empty

### Possible Causes

- processing script failed
- malformed `.bin` file
- incorrect image dimensions
- interrupted processing

### Recommended Checks

Run manually:

```bash
python3 readout/process-exposures-batch.py <exposure_dir>
```

and inspect console output.

---

## Processed Image Dimensions Are Incorrect

### Symptoms

- corrupted previews
- reshape errors
- malformed FITS outputs

### Notes

The current pipeline assumes:

```text
3096 × 2080
```

camera dimensions.

If the camera output format changes, downstream scripts may also require updates.

---

## No Plots Are Generated

### Symptoms

- processing succeeds
- `plots/` directory missing or incomplete

### Possible Causes

- missing encoder file
- no FITS outputs
- timestamp mismatch
- insufficient valid samples

### Recommended Checks

Verify:

```text
processed/fits/
```

contains FITS files.

Also verify:

```text
encoder_data_*.pkl
```

exists inside the exposure directory.

---

## ROI Detection Appears Incorrect

### Symptoms

- ROI jumps between frames
- plots appear noisy
- extracted signal unstable

### Possible Causes

- weak source signal
- hot pixels
- thresholding issue
- source saturation

### Recommended Checks

Generate ROI overlays:

```bash
python3 create-plot.py \
  --save-roi-overlays \
  <exposure_dir> \
  <encoder_pkl>
```

Then inspect:

```text
plots/roi_overlays/
```

for ROI tracking behavior.

---

## Fourier Fits Fail

### Symptoms

Fit log contains:

```text
NO_FIT
```

### Notes

This may occur for:

- very short runs
- low signal-to-noise data
- insufficient angle coverage
- unstable ROI extraction

This warning is not always fatal.

---

# Multi-Run Campaign Issues

## Campaign Processing Stops Early

### Symptoms

- some runs process successfully
- later runs fail

### Possible Causes

- one run produced zero `.bin` files
- acquisition duration too short
- interrupted acquisition

### Notes

This issue appeared during integration testing when acquisition duration was shorter than the time required to save even a single frame.

The test suite was later updated to prevent this failure mode.

---

# Storage and Performance Issues

## Large Disk Usage

### Major Contributors

The following outputs can become very large:

- raw `.bin` files
- FITS files
- ROI overlays
- GIF animations
- campaign directories

### Recommendations

Use:

```text
cleanup_after_processing
```

when appropriate.

Avoid committing large outputs to Git.

Archive older campaigns externally when possible.

---

## Processing Is Slow

### Possible Causes

- too many FITS files
- ROI overlay generation enabled
- GIF generation enabled
- insufficient CPU resources
- SD card / disk bottlenecks

### Recommendations

Adjust:

```text
jobs
```

inside:

```text
config.yml
```

Multiprocessing generally improves throughput significantly.

---

# Remote Operation Issues

## SSH Disconnect During Acquisition

### Recommendations

Use:

```bash
tmux
```

or:

```bash
nohup
```

for long acquisitions.

Example:

```bash
tmux new -s polarimeter
./run-end-to-end.sh --config config.yml
```

Detach using:

```text
Ctrl+b then d
```

---

# Known Limitations

## Hardware-Coupled Design

The current implementation assumes:

- Raspberry Pi environment
- specific encoder hardware
- ZWO ASI178 camera
- current GPIO setup

Porting the system to different hardware may require substantial modification.

---

## Hardcoded Camera Assumptions

Several scripts currently assume:

```text
3096 × 2080
```

sensor dimensions.

Changing camera hardware or output format may require updates across multiple scripts.

---

## Limited Metadata Handling

The current pipeline primarily stores:

- timestamps
- encoder counts
- derived outputs

A more advanced metadata system may be desirable for larger observing campaigns.

---

## No Real-Time Visualization

The pipeline currently performs:

```text
acquire → process → analyze
```

rather than live analysis during acquisition.

Future versions could support real-time monitoring.

---

# Final Notes

Most failures can be isolated by verifying:

1. hardware connectivity
2. raw acquisition outputs
3. processed FITS generation
4. encoder synchronization
5. final plotting behavior

Because the pipeline is modular, individual stages can usually be tested independently.
# Camera Subsystem

## Overview

The camera subsystem is responsible for acquiring raw image exposures from the ZWO ASI178 camera used in the polarimeter system.

This subsystem provides:

- low-level camera communication
- single-exposure acquisition
- continuous exposure acquisition
- raw `.bin` image output
- camera testing and debugging utilities

The camera subsystem is the first stage of the full data acquisition pipeline.

Its outputs are later processed by the readout and analysis pipeline.

---

# Scientific Role

The polarimeter measures intensity variations as the half-wave plate rotates.

The camera subsystem records the image frames used for:

- extracting source intensity
- measuring modulation behavior
- reconstructing polarization-dependent signals

Because the science analysis depends on synchronized camera and encoder data, reliable image acquisition is critical.

---

# Camera Hardware

The system currently uses a:

```text
ZWO ASI178
```

camera connected to the Raspberry Pi.

The acquisition software communicates with the camera through the:

```text
ZWO ASI SDK v1.36
```

The SDK files are stored locally inside:

```text
ground/camera/dependencies/
```

or equivalent setup directories.

---

# Camera Subsystem Layout

The camera subsystem is located in:

```text
ground/camera/
```

Main contents:

```text
camera/
├── capture-exposure.cpp
├── capture-continuous.cpp
├── read-bin.py
├── Makefile
├── dependencies/
├── setup/
└── example-exposures/
```

---

# Main Programs

## `capture-exposure.cpp`

This program captures a single image frame from the camera.

Typical uses:

- camera connectivity testing
- exposure validation
- focus checks
- debugging output formatting
- verifying SDK behavior

The executable produced is typically:

```text
capture-exposure.out
```

---

## `capture-continuous.cpp`

This is the primary acquisition program used during observing runs.

It continuously captures exposures until interrupted.

Responsibilities:

- initialize the camera
- configure exposure settings
- continuously capture frames
- write raw `.bin` outputs
- timestamp filenames
- support long observing runs

The executable produced is typically:

```text
capture-continuous.out
```

This program is usually launched indirectly through:

```bash
./run-end-to-end.sh
```

or:

```bash
readout/continuous-capture.sh
```

rather than being run manually.

---

## `read-bin.py`

This helper script loads and visualizes raw `.bin` files.

It is useful for:

- validating captured data
- checking Bayer structure
- debugging malformed outputs
- verifying image dimensions
- inspecting brightness and signal levels

Example:

```bash
python3 read-bin.py exposure-....bin
```

---

# Building the Camera Programs

The camera subsystem uses a Makefile-based build system.

From the `ground/` directory:

```bash
make
```

or from inside `ground/camera/`:

```bash
make
```

This compiles:

- `capture-exposure.out`
- `capture-continuous.out`

---

# Camera SDK Requirements

The subsystem depends on:

```text
ZWO ASI SDK v1.36
```

Requirements may include:

- SDK shared libraries
- SDK headers
- USB camera support
- correct library paths

If the SDK is missing or incompatible, compilation or runtime initialization may fail.

---

# Raw Image Output

The camera subsystem writes raw binary image files:

```text
.bin
```

Example:

```text
exposure-20260504-220210-186.bin
```

These files contain raw sensor output directly from the camera.

---

# Why Use Raw `.bin` Files?

The pipeline intentionally records raw binary outputs during acquisition because:

- writing raw data is fast
- acquisition should remain lightweight
- FITS generation is computationally heavier
- acquisition reliability is prioritized
- processing can occur later

The raw-first workflow helps prevent dropped frames during long runs.

---

# Expected Image Dimensions

The current processing pipeline assumes image dimensions of:

```text
Width  = 3096
Height = 2080
```

These assumptions are used by:

- `read-bin.py`
- `process-exposures-batch.py`
- downstream FITS conversion

If the camera mode changes, downstream processing scripts may also need updates.

---

# Continuous Acquisition Workflow

A typical acquisition run proceeds as:

```text
Camera initialization
        ↓
Exposure loop begins
        ↓
Frames written into raw/
        ↓
SIGINT or timer stops acquisition
        ↓
Camera closes cleanly
```

Output structure:

```text
exposures-YYYYMMDD-HHMMSS-mmm/
└── raw/
    ├── exposure-....bin
    ├── exposure-....bin
    └── exposure-....bin
```

---

# Running the Camera Manually

## Single exposure

From `ground/camera/`:

```bash
./capture-exposure.out
```

---

## Continuous capture

From `ground/camera/`:

```bash
./capture-continuous.out
```

This continues until interrupted.

---

## Recommended usage

Normally, users should instead run:

```bash
./run-end-to-end.sh
```

which automatically handles:

- output directories
- logging
- encoder synchronization
- processing
- cleanup

---

# Camera Logging

During full pipeline runs, camera output is written to:

```text
camera.log
```

inside the exposure directory.

This log records:

- initialization status
- exposure timing
- saved frame names
- runtime messages
- shutdown behavior

---

# Camera Configuration Parameters

Important acquisition settings include:

- exposure time
- gain
- frame interval
- acquisition duration

These are configured through:

```text
config.yml
```

or overridden via CLI arguments.

Example:

```bash
./run-end-to-end.sh --exposure-time 0.001 --gain 100
```

---

# Camera Integration With the Pipeline

The camera subsystem feeds directly into:

```text
raw .bin files
        ↓
process-exposures-batch.py
        ↓
FITS / PNG products
        ↓
create-plot.py
```

The camera subsystem alone does not perform scientific analysis.

Its purpose is to reliably acquire image data.

---

# Typical Failure Modes

## Camera initialization fails

Possible causes:

- camera disconnected
- USB issue
- SDK mismatch
- permissions problem
- camera already in use

---

## No `.bin` files are written

Possible causes:

- output directory issue
- capture loop failed
- acquisition interrupted early
- exposure settings invalid

---

## Corrupted `.bin` files

Possible causes:

- interrupted writes
- dimension mismatch
- incomplete acquisition
- downstream interpretation errors

---

## Exposure timing inconsistent

Possible causes:

- Raspberry Pi under heavy CPU load
- disk I/O bottleneck
- USB communication instability
- interval too aggressive

---

# Recommended Testing

The repository includes several tests covering the camera subsystem.

These include:

- camera single exposure test
- `.bin` file sanity checks
- `.bin` to FITS conversion tests
- `.bin` to PNG conversion tests
- camera-to-image pipeline integration tests

Run the test suites from:

```bash
ground/test/
```

---

# Hardware Setup Notes

This repository assumes the physical hardware has already been assembled and configured.

For hardware setup details, see:

```text
Baker (2024)
https://doi.org/10.18130/04rq-2w36
```

Additional hardware documentation may also be provided in:

```text
Bass et al. (in preparation)
```

---

# Best Practices

- Verify camera connectivity before observing
- Run short validation captures before long campaigns
- Avoid overloading the Raspberry Pi during acquisition
- Keep raw `.bin` files until processing is validated
- Monitor `camera.log` during long runs
- Use acquire-only mode for long campaigns if needed

---

# Related Pages

- [[05-Running-an-Observation]]
- [[06-Single-Run-Workflow]]
- [[07-Multi-Run-Campaigns]]
- [[09-Motor-and-Encoder-Subsystem]]
- [[10-Readout-and-Analysis]]
- [[11-Testing]]
- [[12-Output-Data-Products]]

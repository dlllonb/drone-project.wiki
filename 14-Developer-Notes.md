

# Developer Notes

## Overview

This page contains implementation notes, architectural decisions, design philosophy, and future development considerations for the drone polarimeter ground pipeline.

Unlike the operational documentation pages, this document is intended primarily for:

- future developers
- maintainers
- research students extending the codebase
- anyone modifying the pipeline architecture

The goal of this page is to explain not only *how* the system works, but also *why certain design decisions were made*.

---

# High-Level Design Philosophy

The pipeline was designed around several major principles:

1. acquisition reliability
2. modular subsystem separation
3. reproducibility
4. recoverability after failures
5. support for long observing campaigns
6. lightweight operation on Raspberry Pi hardware

The system intentionally prioritizes:

```text
robust data acquisition
```

over:

```text
real-time analysis sophistication
```

This design philosophy influenced nearly every architectural decision in the project.

---

# Pipeline Architecture

The project is intentionally divided into multiple subsystems:

```text
camera/
motor/
readout/
```

rather than implemented as a single monolithic script.

This separation improves:

- maintainability
- debugging
- subsystem testing
- hardware isolation
- future extensibility

It also allows individual components to be tested independently.

For example:

- camera acquisition can be tested without encoder hardware
- plotting can be tested using synthetic datasets
- processing can be rerun without recollecting data

---

# Why Acquisition and Processing Are Separated

One of the most important architectural decisions was separating:

```text
acquisition
```

from:

```text
processing
```

This was done intentionally for several reasons.

---

## 1. Acquisition Should Remain Lightweight

During observing runs, the highest priority is preserving raw data.

Real-time processing introduces additional risks:

- CPU contention
- disk bottlenecks
- memory pressure
- multiprocessing instability
- delayed camera writes

The acquisition stage therefore focuses only on:

- recording exposures
- recording encoder measurements
- organizing outputs

while deferring expensive analysis operations.

---

## 2. Processing Is Computationally Expensive

Processing stages include:

- Bayer decoding
- FITS generation
- ROI detection
- multiprocessing image conversion
- Fourier fitting
- GIF generation

These tasks can be significantly slower than acquisition itself.

Separating them allows:

- field acquisition first
- offline processing later
- repeated reprocessing without recollecting data

---

## 3. Recovery After Failures

If processing fails:

```text
raw data still exists
```

This was considered extremely important.

A failed analysis run should not require recollecting observations.

---

# Why Raw `.bin` Files Are Stored First

The camera subsystem writes raw binary outputs directly.

Advantages:

- minimal acquisition overhead
- faster writes
- simpler camera interface
- reduced processing during acquisition

Disadvantages:

- files are not immediately human-readable
- dimensions are currently assumed implicitly
- additional processing stage required

This tradeoff was considered acceptable because:

```text
data preservation reliability > convenience
```

for the acquisition stage.

---

# Campaign-Based Data Organization

Multi-run acquisition uses a nested campaign structure:

```text
campaign/
  run_001/
  run_002/
  run_003/
```

rather than storing all runs in a single directory.

This structure was chosen to:

- simplify organization
- preserve run independence
- support partial reruns
- simplify later archival
- support future batch analysis

It also makes it easier to compare runs collected under similar observing conditions.

---

# Why Bash Was Used for Pipeline Orchestration

The top-level orchestration layer uses Bash scripts:

- `run-end-to-end.sh`
- `multi-run.sh`

rather than implementing orchestration entirely in Python.

Reasons include:

- easier subprocess management
- easier signal handling
- easier integration with compiled binaries
- simpler CLI workflows
- simpler detached execution via `tmux` or `nohup`

The orchestration layer primarily acts as:

```text
workflow glue
```

between Python and compiled components.

---

# Signal Handling and Graceful Shutdown

A major design concern was ensuring acquisition processes terminate cleanly.

The pipeline uses:

```text
SIGINT
```

for controlled shutdown.

This behavior became especially important during integration testing, where earlier implementations sometimes allowed camera acquisition to continue indefinitely.

The current implementation attempts to ensure:

- camera exits cleanly
- motor stops cleanly
- encoder data is flushed to disk
- logs are preserved

before the pipeline terminates.

---

# Encoder Synchronization Strategy

The analysis pipeline associates each exposure with:

```text
nearest encoder timestamp
```

rather than attempting more complicated interpolation schemes.

Advantages:

- simple implementation
- robust behavior
- easy debugging
- computationally lightweight

Disadvantages:

- assumes encoder sampling frequency is sufficiently high
- may introduce small synchronization errors

For the current application, nearest-neighbor matching was considered sufficient.

---

# ROI Detection Philosophy

The ROI detection system intentionally uses:

```text
automatic source detection
```

rather than requiring manual ROI selection.

This was chosen because:

- source position may drift slightly between frames
- long observing runs make manual selection impractical
- automated testing becomes easier

The current algorithm:

1. finds the brightest pixel
2. grows a thresholded blob
3. constructs a bounding box ROI

This approach is relatively simple but worked reliably for the current data.

---

# Testing Philosophy

The project intentionally separates:

```text
unit tests
```

from:

```text
integration tests
```

---

## Unit Tests

Unit tests focus on isolated functionality.

Examples:

- FITS conversion
- plotting with synthetic data
- animation generation
- config parsing

These tests are designed to:

- run quickly
- avoid hardware dependencies
- validate scientific logic

---

## Integration Tests

Integration tests validate full pipeline behavior.

Examples:

- real camera acquisition
- motor + encoder synchronization
- end-to-end pipeline execution
- multi-run campaigns

These tests intentionally validate:

```text
real hardware interaction
```

rather than only isolated software correctness.

---

# Scientific Assumptions

Several scientific assumptions are embedded in the current implementation.

---

## Linear Encoder-to-Angle Mapping

The pipeline assumes:

```text
encoder counts ∝ plate angle
```

with a fixed counts-per-revolution parameter.

---

## Stable Rotation Rate

The analysis implicitly assumes:

- reasonably smooth motor rotation
- sufficiently dense encoder sampling

Large rotational instabilities may reduce synchronization accuracy.

---

## ROI-Based Photometry

Signal extraction assumes:

- the brightest detected region is the true source
- background can be estimated globally
- source morphology remains relatively compact

These assumptions may not generalize to more complicated scenes.

---

# Technical Debt and Current Limitations

Several known limitations remain in the current implementation.

---

## Hardcoded Camera Dimensions

Several scripts currently assume:

```text
3096 × 2080
```

sensor dimensions.

A more flexible metadata-driven approach would improve portability.

---

## Hardware-Coupled Architecture

The pipeline is currently tightly coupled to:

- Raspberry Pi hardware
- current GPIO setup
- ZWO camera hardware
- existing encoder configuration

Porting to other systems would likely require nontrivial modification.

---

## Limited Metadata Infrastructure

The current output system primarily stores:

- logs
- timestamps
- encoder data
- processed outputs

A future system could support:

- richer FITS metadata
- observing condition tracking
- automatic experiment manifests
- database-backed campaign indexing

---

## No Real-Time Analysis

The current pipeline performs:

```text
acquire → process → analyze
```

rather than live visualization.

This was a deliberate tradeoff favoring acquisition reliability.

---

# Potential Future Improvements

Several extensions could significantly improve the system.

---

## Real-Time Monitoring Dashboard

Possible additions:

- live frame previews
- live intensity plots
- encoder monitoring
- live synchronization diagnostics

---

## Improved Metadata Handling

Possible additions:

- automatic FITS header population
- observing metadata database
- hardware state logging
- environmental monitoring

---

## Improved Statistical Analysis

Potential future work:

- uncertainty propagation
- weighted fitting
- Bayesian parameter estimation
- more sophisticated polarization modeling

---

## Hardware Abstraction Layer

The current codebase assumes specific hardware.

A future abstraction layer could support:

- alternative cameras
- alternative encoders
- different motor drivers
- simulation backends

---

## Live Processing Pipeline

Future versions could potentially support:

```text
simultaneous acquisition + analysis
```

although this would require significantly more careful concurrency and resource management.

---

# Notes for Future Developers

Several areas are especially important to understand before modifying the system.

---

## Camera Dimension Assumptions

If camera output format changes, update:

- `read-bin.py`
- `process-exposures-batch.py`
- any FITS conversion logic

---

## Encoder Synchronization Logic

Timestamp matching logic is centralized primarily inside:

```text
create-plot.py
```

Changes to encoder behavior may require updates there.

---

## Acquisition Timing

Very short acquisition durations may fail to produce valid `.bin` outputs.

This issue appeared during integration testing and should be considered when modifying timing behavior.

---

## Large Output Generation

ROI overlays and GIF generation can produce very large outputs.

Future improvements may require:

- compression
- selective frame export
- configurable retention policies

---

# Final Remarks

The current system represents a balance between:

- scientific usability
- engineering simplicity
- hardware reliability
- development time constraints

The architecture intentionally prioritizes:

```text
robust reproducible acquisition
```

over maximum software sophistication.

Future extensions could significantly expand the system, but the current implementation already provides:

- automated acquisition
- synchronized encoder logging
- reproducible processing
- plotting and visualization
- campaign organization
- automated testing

within a modular research-oriented pipeline.
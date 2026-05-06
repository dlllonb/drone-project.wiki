# Testing

## Overview

The polarimeter pipeline includes both:

- unit tests
- integration tests

These tests were developed to validate:

- individual processing components
- data conversion correctness
- synchronization logic
- plotting functionality
- hardware communication
- end-to-end pipeline execution

The testing framework was designed to support both:

- software-only validation
- full hardware-in-the-loop testing

---

# Testing Philosophy

The pipeline contains multiple interacting subsystems:

- camera acquisition
- motor control
- encoder logging
- FITS conversion
- timestamp synchronization
- ROI detection
- plotting and fitting

Because failures in one stage can propagate into later stages, testing was divided into:

## Unit Tests

Small tests that validate isolated components.

Examples:

- FITS conversion
- plot generation
- GIF generation
- config loading

---

## Integration Tests

Full-system tests involving:

- real hardware
- camera acquisition
- encoder logging
- synchronized processing
- complete pipeline execution

---

# Test Directory Structure

Testing files are located in:

```text
ground/test/
```

Typical layout:

```text
test/
├── README.md
├── run_unit_tests.sh
├── run_integration_tests.sh
├── run_all_tests.sh
├── sample_data/
├── synthetic_data/
└── test_runs/
```

---

# Running Tests

## Run unit tests

```bash
bash test/run_unit_tests.sh
```

---

## Run integration tests

```bash
bash test/run_integration_tests.sh
```

---

## Run all tests

```bash
bash test/run_all_tests.sh
```

This executes:

1. unit tests
2. integration tests
3. final summary reporting

---

# Unit Tests

Unit tests validate isolated software behavior without requiring the complete acquisition pipeline.

Some unit tests can run without hardware.

---

# Config Loading Test

## Purpose

Verify that:

```text
load-config.py
```

correctly:

- reads `config.yml`
- resolves defaults
- applies command-line overrides
- exports expected variables

---

## What is validated

- configuration parsing
- numeric value loading
- CLI override behavior
- environment export correctness

---

# Single `.bin` Conversion Test

## Purpose

Verify that a single raw camera frame can be processed into:

- FITS
- PNG preview products

---

## What is validated

- raw image parsing
- Bayer interpretation
- FITS generation
- image writing
- output directory creation

---

# Batch Conversion Test

## Purpose

Verify that multiple `.bin` files can be processed sequentially.

---

## What is validated

- batch traversal
- multiprocessing behavior
- output naming
- repeated image generation

---

# `process-exposures-batch.py` Test

## Purpose

Validate the full exposure processing pipeline using sample data.

---

## What is validated

- multi-file processing
- FITS creation
- preview generation
- pipeline robustness

---

# Synthetic Plot Test

## Purpose

Verify that:

```text
create-plot.py
```

can successfully fit synthetic sinusoidal data.

---

## What is validated

- encoder synchronization logic
- harmonic fitting
- folded angle generation
- plot creation
- fit log generation

---

## Why synthetic data is important

Synthetic data allows:

- deterministic testing
- controlled modulation structure
- reproducible validation
- debugging independent of hardware noise

This is one of the most scientifically important tests in the repository.

---

# Animation Generation Test

## Purpose

Verify that:

```text
create-animation.py
```

can generate GIF animations from image sequences.

---

## What is validated

- image loading
- frame ordering
- GIF encoding
- output writing

---

# Processed Image Dimension Test

## Purpose

Verify that generated image products have expected dimensions.

---

## What is validated

- sensor dimension assumptions
- reshape correctness
- FITS size consistency
- PNG dimension consistency

---

# Batch Ordering Test

## Purpose

Verify that exposure batches are processed in deterministic order.

---

## Why this matters

Correct ordering is important because:

- timestamps are sequential
- encoder matching depends on ordering
- animations require proper frame sequence

---

# Repeated Plot Generation Test

## Purpose

Verify that:

```text
create-plot.py
```

can be run repeatedly without requiring manual cleanup.

---

## What is validated

- output overwriting behavior
- directory reuse
- idempotent processing

---

# Motor Control Script Test

## Purpose

Verify that the low-level motor control scripts execute successfully.

This test validates:

```text
motor/scripts/motor_control.sh
```

---

## What is validated

- pigpiod availability
- shell script execution
- motor command dispatch
- enable/disable behavior

---

# Integration Tests

Integration tests validate the complete system using real hardware.

These tests are intended to verify:

- subsystem interaction
- synchronization
- acquisition reliability
- scientific output generation

---

# Camera Single Exposure Test

## Purpose

Verify that the camera can capture at least one exposure.

---

## What is validated

- camera connectivity
- SDK initialization
- exposure acquisition
- raw file writing

---

# Camera Output Sanity Test

## Purpose

Verify that captured `.bin` files are:

- non-empty
- correctly sized
- structurally valid

---

## Why this matters

A file may exist while still containing corrupted or incomplete data.

This test helps detect:

- interrupted writes
- SDK failures
- malformed captures

---

# Encoder + Motor Data Collection Test

## Purpose

Run the motor and encoder together and validate encoder output.

---

## What is validated

- encoder communication
- timestamp generation
- count recording
- file creation
- synchronized logging

---

## Additional validation

The test also verifies:

- counts increase approximately linearly with time
- encoder timestamps are monotonic
- encoder samples are non-empty

---

# Camera-to-Image Pipeline Test

## Purpose

Verify that real captured exposures can be converted into usable outputs.

---

## What is validated

- acquisition
- `.bin` generation
- FITS conversion
- preview image generation
- output dimensions

---

# End-to-End Pipeline Test

## Purpose

Validate the complete scientific pipeline.

This is the most important integration test.

---

## Pipeline tested

```text
camera acquisition
        ↓
encoder logging
        ↓
raw .bin outputs
        ↓
FITS conversion
        ↓
plot generation
        ↓
harmonic fitting
```

---

## What is validated

- subsystem coordination
- timing synchronization
- folder organization
- processing correctness
- scientific output generation

---

## Expected outputs

Successful execution should produce:

- raw `.bin` files
- FITS outputs
- PNG previews
- encoder `.pkl`
- plots
- fit logs

---

# Multi-Run Campaign Test

## Purpose

Verify repeated acquisition behavior across multiple runs.

---

## What is validated

- campaign directory creation
- repeated acquisition
- repeated processing
- run isolation
- multi-run automation

---

## Why this matters

The scientific use case often involves:

- repeated observations
- repeated calibrations
- parameter sweeps
- long observing sessions

This test validates that the campaign system behaves correctly under repeated execution.

---

# Automatic Cleanup

Integration tests automatically remove previous:

```text
test/test_runs/
```

outputs before execution.

This prevents:

- disk usage growth
- stale output confusion
- accidental reuse of previous results

---

# Test Output Reporting

The test framework prints:

- `[TEST]` for test start
- `[PASS]` for successful tests
- `[FAIL]` for failed tests
- `[INFO]` for informational logging
- `[WARN]` for non-fatal warnings

Example:

```text
[PASS] End-to-end pipeline passed
```

---

# Final Test Summary

When:

```bash
bash test/run_all_tests.sh
```

is executed, the framework prints a final summary indicating whether:

- all unit tests passed
- all integration tests passed
- the overall pipeline validated successfully

---

# Hardware Requirements for Integration Tests

Integration tests require:

- Raspberry Pi
- ZWO ASI178 camera
- motor controller
- quadrature encoder
- pigpiod
- camera SDK installation

Without hardware connected, hardware-dependent tests will fail.

---

# Software Requirements

Typical requirements include:

- Python 3.10+
- numpy
- scipy
- matplotlib
- astropy
- pillow
- pyyaml
- pigpio
- ZWO ASI SDK

See:

```text
requirements.txt
```

for the complete software environment.

---

# Scientific Importance of Testing

Testing is especially important for scientific software because failures may not always produce obvious crashes.

Incorrect synchronization, fitting behavior, or angle reconstruction could still generate visually plausible but scientifically incorrect results.

The testing framework helps ensure:

- reproducibility
- synchronization correctness
- scientific reliability
- processing consistency

---

# Recommended Workflow

During development:

```bash
bash test/run_unit_tests.sh
```

After major pipeline changes:

```bash
bash test/run_integration_tests.sh
```

Before releases or observing sessions:

```bash
bash test/run_all_tests.sh
```

---

# Future Improvements

Possible future testing additions include:

- hardware mocking
- automated CI pipelines
- synthetic encoder corruption tests
- stress testing
- long-duration acquisition tests
- timing jitter analysis
- ROI robustness benchmarks

---

# Related Pages

- [[05-Running-an-Observation]]
- [[06-Single-Run-Workflow]]
- [[07-Multi-Run-Campaigns]]
- [[08-Camera-Subsystem]]
- [[09-Motor-and-Encoder-Subsystem]]
- [[10-Readout-and-Analysis]]
- [[12-Output-Data-Products]]



# Installation and Setup

## Overview

This page describes the software environment, dependencies, build steps, and setup assumptions for the drone polarimeter ground pipeline.

The software is primarily intended to run on a Raspberry Pi connected to:

- a ZWO ASI178 camera
- the motor controller
- the quadrature encoder hardware
- the polarimeter mechanical assembly

The software environment combines:

- Python scripts
- shell scripts
- compiled C/C++ programs
- the ZWO ASI SDK
- Raspberry Pi GPIO/motor control utilities

---

## Supported Operating Environment

The project was developed and tested primarily on:

- Raspberry Pi OS (Debian-based Linux)
- Python 3.10+
- GNU Make
- GCC / G++

The pipeline assumes a Unix-like shell environment with:

```bash
bash
python3
make
gcc
g++
```

available from the command line.

---

## Repository Layout

The operational software lives in the `ground/` directory:

```text
ground/
├── camera/
├── motor/
├── readout/
├── test/
├── config.yml
├── load-config.py
├── run-end-to-end.sh
├── multi-run.sh
└── Makefile
```

The top-level scripts are intended to be run from inside `ground/`.

---

## Clone the Repository

Example:

```bash
git clone <repo-url>
cd drone-project/ground
```

---

## Python Environment

A Python virtual environment is strongly recommended.

Example:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

The repository includes a `requirements.txt` file documenting the Python packages used during development.

---

## Required Python Packages

The processing and analysis pipeline depends on packages including:

- numpy
- scipy
- matplotlib
- astropy
- pandas
- pillow
- imageio
- pyyaml

Additional packages may be required depending on optional analysis workflows.

---

## ZWO ASI SDK

The camera subsystem depends on the ZWO ASI SDK.

Development and testing used:

```text
ZWO ASI SDK version 1.36
```

The SDK is expected to be installed locally and accessible during compilation.

In the development environment, SDK files were located under:

```text
/home/declan/drone-project/ground/
```

within the camera subsystem resources.

### Important

The exact SDK install path may vary between systems.

If camera compilation fails, verify:

- SDK headers are present
- library paths are correct
- the Makefile references the proper locations

---

## Building the Compiled Components

The repository contains compiled components for:

- camera acquisition
- encoder logging

These are built using the top-level Makefile.

From `ground/`:

```bash
make
```

This should build:

```text
camera/capture-exposure.out
camera/capture-continuous.out
motor/quad_enc/record-encoder-data
```

If compilation succeeds, the system is ready for acquisition.

---

## Motor Control Requirements

The motor subsystem depends on:

```text
pigpio
pigpiod
```

The daemon must be running before motor control will function correctly.

Check status:

```bash
sudo systemctl status pigpiod
```

Start manually if needed:

```bash
sudo pigpiod
```

Some scripts automatically check or start the daemon.

---

## Hardware Assumptions

The software assumes that the hardware system has already been assembled and connected correctly.

This includes:

- camera connected and recognized
- encoder connected through the expected serial interface
- motor driver powered and connected
- Raspberry Pi GPIO functionality working
- rotating optical assembly installed

Detailed hardware setup should follow:

- Baker (2024): https://doi.org/10.18130/04rq-2w36
- Bass et al. (in preparation)

This wiki focuses primarily on the software pipeline rather than the mechanical or electrical assembly.

---

## Recommended First-Time Bring-Up Procedure

After cloning and building the repository:

### 1. Verify camera compilation

```bash
make
```

### 2. Verify camera connectivity

Run:

```bash
./camera/capture-exposure.out
```

or:

```bash
bash test/run_integration_tests.sh
```

### 3. Verify motor control

Run:

```bash
bash motor/scripts/motor_test.sh
```

The motor should visibly respond.

### 4. Verify encoder logging

Run the integration tests:

```bash
bash test/run_integration_tests.sh
```

and confirm that encoder `.pkl` files are produced.

### 5. Run a short full pipeline test

```bash
./run-end-to-end.sh --duration-s 10
```

Verify that:

- raw `.bin` files appear
- FITS files are generated
- plots are created
- encoder data is saved

---

## Testing the Installation

The repository includes both unit/script-level tests and hardware integration tests.

### Unit tests

```bash
bash test/run_unit_tests.sh
```

These validate:

- config loading
- FITS generation
- PNG generation
- synthetic plotting
- GIF generation
- sample processing logic

### Integration tests

```bash
bash test/run_integration_tests.sh
```

These validate:

- live camera capture
- motor control
- encoder logging
- camera-to-image conversion
- full end-to-end operation
- multi-run campaigns

### Full test suite

```bash
bash test/run_all_tests.sh
```

The combined runner summarizes both unit and integration test results.

---

## Common Setup Problems

### Camera binaries fail to compile

Check:

- ZWO SDK installation
- include/library paths
- compiler availability

---

### Camera connects but exposures fail

Check:

- USB connectivity
- camera permissions
- power delivery
- exposure settings

---

### Motor does not move

Check:

- pigpiod is running
- GPIO access permissions
- motor driver power
- motor wiring

---

### Encoder count does not change

Check:

- serial connection
- encoder power
- encoder register configuration
- mechanical coupling to the motor

---

### Integration tests hang

Check:

- camera access conflicts
- stale motor processes
- zombie acquisition scripts
- hardware not shutting down cleanly after prior runs

---

## Recommended Next Reading

After installation, continue with:

- [[02-Hardware-Overview]]
- [[03-Pipeline-Architecture]]
- [[05-Running-an-Observation]]
# Drone Polarimeter Ground System Wiki

## Overview

This wiki documents the software pipeline for the drone polarimeter ground-test system. The project combines camera acquisition, motor control, encoder logging, raw image processing, and polarization-oriented plotting into a reproducible workflow.

The system is designed to support laboratory and field testing of a rotating half-wave plate polarimeter. During a run, the software:

1. Spins the polarimeter mechanism using the motor subsystem
2. Records encoder counts as a function of time
3. Captures camera exposures from a ZWO ASI178 camera
4. Converts raw `.bin` images into FITS and PNG products
5. Matches each exposure to the nearest encoder measurement
6. Extracts signal intensity from the image data
7. Produces intensity-versus-angle plots and fit logs

The primary code lives in the `ground/` directory of the repository.

---

## Scientific Goal

The scientific goal of this project is to support controlled polarization measurements using a rotating optical element and synchronized camera/encoder data.

For a rotating half-wave plate system, the measured signal intensity varies periodically with optical rotation angle. By recording both camera intensity and encoder position, the pipeline can reconstruct intensity as a function of plate angle and fit harmonic models to the folded signal.

The core analysis product is therefore:

```text
measured intensity → matched encoder angle → folded angle plot → Fourier fit
```

This allows the system to characterize polarization-dependent behavior and verify that the camera, motor, encoder, and processing software work together as a coherent scientific instrument.

---

## High-Level Pipeline

```text
Camera + Motor + Encoder Hardware
              |
              v
      run-end-to-end.sh
              |
              v
    Raw .bin images + encoder .pkl
              |
              v
 process-exposures-batch.py
              |
              v
       FITS files + PNG previews
              |
              v
        create-plot.py
              |
              v
 Intensity-vs-angle plots + fit logs
```

For repeated observations, `multi-run.sh` wraps `run-end-to-end.sh` and organizes each run into a campaign directory.

---

## Main Entry Points

Most users should interact with the system through the top-level scripts in `ground/`.

### Single full run

```bash
./run-end-to-end.sh --config config.yml
```

### Acquire data only

```bash
./run-end-to-end.sh --mode acquire-only --duration-s 60
```

### Process existing data

```bash
./run-end-to-end.sh --mode process-only --exposure-dir exposures-...
```

### Multi-run campaign

```bash
./multi-run.sh 5 60 --mode full --config config.yml
```

---

## Repository Layout

```text
ground/
├── camera/                 # ZWO camera acquisition code
├── motor/                  # Motor control and encoder logging
├── readout/                # Raw image processing, plotting, and animation
├── test/                   # Unit/script-level and hardware integration tests
├── config.yml              # Default acquisition and processing settings
├── load-config.py          # Config loader and CLI override bridge
├── run-end-to-end.sh       # Main single-run pipeline
├── multi-run.sh            # Multi-run campaign wrapper
└── Makefile                # Builds camera and encoder compiled components
```

---

## Documentation Map

Use the pages below to navigate the project documentation.

| Page | Description |
|---|---|
| [[01-Installation-and-Setup]] | Software dependencies, build steps, and setup assumptions |
| [[02-Hardware-Overview]] | Camera, motor, encoder, and polarimeter hardware overview |
| [[03-Pipeline-Architecture]] | How the major software components work together |
| [[04-Configuration-System]] | `config.yml`, CLI overrides, and `load-config.py` |
| [[05-Running-an-Observation]] | Practical operator workflow for running the system |
| [[06-Single-Run-Workflow]] | Detailed explanation of `run-end-to-end.sh` |
| [[07-Multi-Run-Campaigns]] | Campaign-level usage with `multi-run.sh` |
| [[08-Camera-Subsystem]] | ZWO camera acquisition subsystem |
| [[09-Motor-and-Encoder-Subsystem]] | Motor control and encoder logging subsystem |
| [[10-Readout-and-Analysis]] | FITS generation, ROI extraction, plotting, and fitting |
| [[11-Testing]] | Unit tests, integration tests, and validation strategy |
| [[12-Output-Data-Products]] | Raw data, FITS, PNGs, plots, logs, and campaign structure |
| [[13-Known-Issues-and-Troubleshooting]] | Common failures and debugging notes |
| [[14-Developer-Notes]] | Design rationale, limitations, and future improvements |

---

## Testing Status

The project includes both software-only tests and hardware integration tests.

### Unit / script-level tests

```bash
bash test/run_unit_tests.sh
```

These validate configuration loading, raw data processing, synthetic plotting, animation generation, and sample encoder data sanity.

### Hardware integration tests

```bash
bash test/run_integration_tests.sh
```

These validate live camera acquisition, motor control, encoder logging, camera-to-image processing, end-to-end operation, and multi-run campaign behavior.

### Full suite

```bash
bash test/run_all_tests.sh
```

Integration test outputs are written under `test/test_runs/` and are cleaned automatically unless `KEEP_TEST_OUTPUTS=1` is set.

---

## Current Capabilities

The current pipeline supports:

- single-run acquisition and processing
- multi-run campaign acquisition
- acquire-only and process-only workflows
- raw `.bin` capture from the ZWO camera
- FITS generation with Bayer-channel extensions
- PNG preview generation
- encoder `.pkl` logging
- exposure-to-encoder timestamp matching
- ROI-based intensity extraction
- intensity-versus-angle plotting
- Fourier fitting of folded angle data
- optional ROI overlay frame generation
- optional GIF animation generation
- unit and hardware integration testing

---

## Notes on Hardware Documentation

This wiki focuses on the software pipeline and operational workflow. Hardware setup should follow the project hardware documentation described in Baker (2024), https://doi.org/10.18130/04rq-2w36, and Bass et al. (in preparation).

The software assumes that the camera, motor, encoder, and polarimeter hardware have already been assembled and connected according to that hardware design.

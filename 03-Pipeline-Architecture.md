

# Pipeline Architecture

## Overview

The drone polarimeter ground system is organized as a modular acquisition and analysis pipeline.

The software is designed to:

- coordinate camera and encoder acquisition
- organize outputs reproducibly
- separate acquisition from processing
- support both single runs and repeated campaigns
- generate scientifically usable polarization analysis products

The pipeline combines:

- shell orchestration scripts
- Python processing and analysis code
- compiled camera acquisition binaries
- compiled encoder logging code

The system is centered around the top-level orchestration scripts:

```text
run-end-to-end.sh
multi-run.sh
```

---

## High-Level Architecture

The overall software architecture is:

```text
                    +-------------------+
                    |   config.yml      |
                    +-------------------+
                              |
                              v
                    +-------------------+
                    | load-config.py    |
                    +-------------------+
                              |
                              v
                  +-----------------------+
                  | run-end-to-end.sh     |
                  +-----------------------+
                    |        |        |
                    |        |        |
                    v        v        v
             +--------+  +--------+  +-------------------+
             | Motor  |  | Camera |  | Readout Pipeline  |
             +--------+  +--------+  +-------------------+
                 |           |                 |
                 v           v                 v
        encoder_data.pkl   raw .bin      FITS / PNG / plots
```

For repeated observing sessions:

```text
multi-run.sh
       |
       v
run-end-to-end.sh (repeated)
```

---

## Major Pipeline Stages

The pipeline can be divided into four major stages:

1. Configuration loading
2. Data acquisition
3. Data processing
4. Scientific analysis and plotting

---

# 1. Configuration Layer

## `config.yml`

The configuration system begins with:

```text
config.yml
```

This file defines default values for:

- acquisition timing
- camera settings
- motor behavior
- processing options
- plotting options
- cleanup behavior

Example categories include:

```text
exposure_time
gain
interval
duration_s
spin_rate
jobs
counts_per_rev
```

---

## `load-config.py`

The configuration loader:

```text
load-config.py
```

acts as a bridge between:

- YAML configuration
- CLI overrides
- shell environment variables

Responsibilities include:

- reading `config.yml`
- validating settings
- applying CLI overrides
- exporting resolved values to the shell environment

This allows:

```bash
./run-end-to-end.sh --duration-s 60
```

without permanently modifying the configuration file.

---

# 2. Acquisition Layer

## Overview

The acquisition stage is responsible for collecting:

- camera exposures
- encoder measurements

in a synchronized manner.

The acquisition layer consists primarily of:

```text
run-end-to-end.sh
motor-spin-logger.py
continuous-capture.sh
capture-continuous.out
record-encoder-data
```

---

## Main Orchestrator: `run-end-to-end.sh`

The primary orchestration script is:

```text
run-end-to-end.sh
```

This script coordinates all major pipeline stages.

Responsibilities include:

- loading configuration
- creating deterministic output directories
- starting motor + encoder logging
- launching camera acquisition
- handling shutdown behavior
- moving encoder outputs into run folders
- launching processing scripts
- launching plotting scripts
- optionally generating animations

This is the primary operational entry point for most users.

---

## Acquisition Modes

The architecture intentionally separates acquisition from processing.

Three modes are supported:

---

### Full mode

```text
--mode full
```

Pipeline:

```text
Acquire data
    ->
Process data
    ->
Generate plots
```

This is the standard workflow.

---

### Acquire-only mode

```text
--mode acquire-only
```

Pipeline:

```text
Acquire data only
```

Used when:

- observing sessions are long
- processing should occur later
- acquisition reliability is prioritized
- field collection is preferred over live processing

---

### Process-only mode

```text
--mode process-only
```

Pipeline:

```text
Existing exposure folder
      ->
Process + plot only
```

Used when:

- rerunning analysis
- testing processing changes
- acquisition has already completed

---

# 3. Camera Acquisition Architecture

## Camera Wrapper Layer

The shell wrapper:

```text
readout/continuous-capture.sh
```

handles:

- output directory creation
- logging
- acquisition organization
- launching the compiled camera binary

This layer isolates operational acquisition logic from low-level SDK code.

---

## Low-Level Camera Layer

Actual camera acquisition is performed by:

```text
camera/capture-continuous.out
```

which is compiled from:

```text
camera/capture-continuous.cpp
```

Responsibilities include:

- connecting to the ZWO camera
- configuring exposure settings
- acquiring frames continuously
- writing raw `.bin` outputs

---

## Raw Data Design Choice

The system writes:

```text
raw .bin files
```

instead of FITS files during acquisition.

This was an intentional design decision because:

- raw writes are faster
- acquisition remains lightweight
- fewer operations occur during observing
- processing can be repeated later
- acquisition stability is prioritized

The processing stage later converts these raw outputs into higher-level scientific formats.

---

# 4. Motor and Encoder Architecture

## Motor Layer

Motor control is handled through:

```text
motor/scripts/motor_control.sh
```

and coordinated by:

```text
motor-spin-logger.py
```

Responsibilities include:

- starting motor rotation
- maintaining spin behavior
- stopping the motor cleanly

---

## Encoder Layer

Encoder logging is handled by:

```text
motor/quad_enc/record-encoder-data
```

compiled from:

```text
record-encoder-data.c
```

Responsibilities include:

- reading encoder counts
- timestamping measurements
- recording count-vs-time data
- writing `.pkl` outputs

---

## Encoder Synchronization Design

The encoder subsystem runs independently from the camera.

Synchronization occurs later during analysis using:

```text
timestamp matching
```

rather than direct hardware triggering.

For each exposure:

```text
nearest encoder timestamp
```

is selected.

This design simplifies acquisition and avoids requiring tight hardware-level synchronization.

---

# 5. Processing Architecture

## Batch Processing Layer

Raw image conversion is handled by:

```text
process-exposures-batch.py
```

Responsibilities include:

- reading raw `.bin` files
- reshaping sensor data
- generating FITS outputs
- generating PNG previews
- multiprocessing support

Outputs include:

```text
processed/fits/
processed/color/
processed/green/
```

---

## Multiprocessing Design

The processing stage supports multiprocessing because:

- FITS generation can be CPU intensive
- large runs may contain many frames
- processing is independent per exposure

This improves throughput substantially compared to single-threaded processing.

---

# 6. Scientific Analysis Architecture

## Main Analysis Script

The core scientific analysis occurs in:

```text
create-plot.py
```

This script converts processed exposures into:

```text
intensity-vs-angle scientific products
```

---

## Analysis Pipeline

For each FITS exposure:

```text
Locate ROI
    ->
Estimate background
    ->
Compute signal metrics
    ->
Match encoder timestamp
    ->
Convert counts to angle
    ->
Generate plots
```

---

## Signal Metrics

Several intensity metrics are computed:

- one_pixel
- ROI_sum
- ROI_average
- ROI_median

This allows comparison between different extraction strategies.

---

## Angle Folding

Encoder counts are converted into normalized rotational angle.

The folded angle representation allows:

```text
multiple rotations
      ->
single periodic cycle
```

for cleaner analysis.

---

## Fourier Fitting

The plotting stage optionally fits harmonic models to the folded data.

This supports extraction of polarization-related periodic structure.

Fit results are written into:

```text
fitlog_*.log
```

---

# 7. Animation Architecture

Optional GIF generation is handled by:

```text
create-animation.py
```

This utility converts sequences of:

- processed frames
- ROI overlays

into animated visualizations.

This is primarily useful for:

- debugging
- presentations
- validating ROI tracking behavior

rather than core scientific analysis.

---

# 8. Notebook Demonstration Architecture

A Jupyter notebook is included as a post-acquisition scientific walkthrough:

```text
doc/Polarimeter_Data_Analysis_Demo.ipynb
```

The notebook is not intended to control the camera, motor, or encoder directly. Hardware operation should remain in the shell-based acquisition scripts.

Instead, the notebook demonstrates how completed data products are interpreted after a run. It assumes the user has already collected data and placed an exposure directory and matching `encoder_data_*.pkl` file in `ground/doc/`.

The notebook walks through:

- locating a completed exposure directory
- loading FITS products
- loading encoder `.pkl` data
- plotting encoder count versus time
- matching exposure timestamps to encoder counts
- performing simplified ROI photometry
- converting encoder counts to folded plate angle
- fitting a simple harmonic model
- comparing notebook-generated plots to pipeline-generated plots

This provides a readable scientific demonstration of the analysis logic while keeping operational hardware control in the tested command-line pipeline.

---

# 9. Output Organization Architecture

## Single-Run Layout

Each acquisition produces a deterministic run folder:

```text
exposures-YYYYMMDD-HHMMSS-mmm_PID/
```

Typical contents:

```text
raw/
processed/
plots/
encoder_data_*.pkl
camera.log
motor.log
run_config.log
run_command.log
```

---

## Campaign Layout

Repeated runs are grouped into campaign directories:

```text
campaign-YYYYMMDD-HHMMSS/
    run_001/
    run_002/
    run_003/
```

This improves:

- reproducibility
- organization
- long-session management
- later reprocessing

---

# 10. Testing Architecture

The repository includes both:

- unit/script-level tests
- hardware integration tests

---

## Unit Tests

Unit tests validate:

- configuration loading
- raw data conversion
- plotting behavior
- GIF generation
- sample datasets

without requiring live hardware.

---

## Integration Tests

Integration tests validate:

- live camera acquisition
- motor control
- encoder logging
- full end-to-end execution
- campaign workflows

These tests validate that the complete hardware/software stack functions correctly together.

---

# 11. Design Philosophy

Several architectural choices were made intentionally.

---

## Separation of Acquisition and Processing

This is one of the most important design decisions.

Advantages include:

- more reliable acquisition
- easier recovery from processing failures
- rerunnable analysis
- simpler debugging
- lower acquisition overhead

---

## Raw-First Storage

Writing raw `.bin` data first:

- minimizes acquisition complexity
- avoids expensive FITS operations during observing
- supports later reprocessing

---

## Modular Subsystems

The architecture separates:

- camera code
- motor code
- processing code
- plotting code
- orchestration logic

This makes debugging and future modification substantially easier.

---

## Reproducibility

Each run stores:

- logs
- resolved config values
- command invocations
- generated outputs

This improves scientific reproducibility and debugging.

---

# Recommended Next Reading

Continue with:

- [[04-Configuration-System]]
- [[05-Running-an-Observation]]
- [[06-Single-Run-Workflow]]
- [[07-Multi-Run-Campaigns]]
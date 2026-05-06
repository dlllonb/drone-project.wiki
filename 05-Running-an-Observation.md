

# Running an Observation

## Overview

This page describes the standard operational workflow for running the drone polarimeter ground pipeline.

The system supports:

- single-run observations
- repeated multi-run campaigns
- acquisition-only operation
- deferred processing
- processing previously collected data

In most cases, users should operate the system through:

- `run-end-to-end.sh`
- `multi-run.sh`

rather than calling subsystem scripts manually.

---

# Typical Observation Workflow

A normal observing session generally follows this sequence:

```text
1. Power and connect hardware
2. SSH into Raspberry Pi
3. Verify camera and motor systems
4. Configure acquisition parameters
5. Start acquisition pipeline
6. Monitor logs/output
7. Verify generated outputs
8. Optionally rerun processing later
```

---

# Hardware Bring-Up

## Hardware setup reference

Detailed hardware assembly and wiring procedures are documented externally.

See:

- Baker (2024)
- Bass et al. (in preparation)

The software repository assumes the hardware system has already been assembled and configured correctly.

---

## Minimum required hardware

Typical operation requires:

- Raspberry Pi
- ZWO ASI178 camera
- motor driver/controller
- quadrature encoder system
- motorized half-wave plate assembly
- appropriate power supplies

---

## Power-on checklist

Before beginning acquisition, verify:

- camera is connected via USB
- encoder interface is connected
- encoder/interface board power is enabled
- motor controller is connected
- Raspberry Pi is reachable
- storage space is available

---

# Connecting to the Raspberry Pi

Typical remote connection:

```bash
ssh <username>@<raspberry-pi-address>
```

Example:

```bash
ssh pi@192.168.x.x
```

If operating remotely from off-site networks, VPN access may also be required.

---

# Preparing the Software Environment

## Navigate to the repository

```bash
cd ~/drone-project/ground
```

---

## Activate Python environment

If using a virtual environment:

```bash
source .venv/bin/activate
```

---

## Build required binaries

Before acquisition:

```bash
make
```

This builds:

- camera binaries
- encoder binaries

---

## Verify `pigpiod`

The motor subsystem depends on the `pigpiod` daemon.

Check status:

```bash
sudo systemctl status pigpiod
```

If necessary:

```bash
sudo pigpiod
```

---

# Configuration

The default runtime configuration is stored in:

```text
config.yml
```

This controls:

- exposure time
- gain
- frame interval
- acquisition duration
- motor spin rate
- processing options
- plotting behavior
- cleanup settings

See:

- [[04-Configuration-System]]

for full configuration details.

---

# Running a Standard Observation

## Recommended full pipeline

The most common workflow is:

```bash
./run-end-to-end.sh --config config.yml
```

This automatically:

1. Starts the motor and encoder logger
2. Starts camera acquisition
3. Creates organized output folders
4. Stops acquisition cleanly
5. Processes raw exposures
6. Generates plots
7. Saves logs and config snapshots

---

## Example runtime flow

Typical runtime stages:

```text
Stage 1/4: Starting motor logger
Stage 2/4: Starting camera capture
Stage 3/4: Locating encoder pkl
Stage 4/4: Processing .bin -> outputs
```

---

# Output Structure

A completed run produces a directory similar to:

```text
exposures-YYYYMMDD-HHMMSS-mmm_PID/
├── raw/
├── processed/
├── plots/
├── encoder_data_*.pkl
├── camera.log
├── motor.log
├── run_config.log
└── run_command.log
```

---

# Running Multi-Run Campaigns

## Example

Run 5 observations of 60 seconds each:

```bash
./multi-run.sh 5 60
```

This creates:

```text
campaign-YYYYMMDD-HHMMSS/
├── run_001/
├── run_002/
├── run_003/
├── run_004/
├── run_005/
└── campaign.log
```

---

## Why campaigns are useful

Campaign mode is useful for:

- repeated measurements
- testing stability
- comparing observing conditions
- collecting larger datasets
- overnight operation

---

# Acquisition-Only Mode

Sometimes acquisition should be separated from processing.

This is useful because:

- processing may be slow
- field acquisition should remain lightweight
- processing failures should not require recollection
- large campaigns may be processed later

---

## Single-run acquisition only

```bash
./run-end-to-end.sh --mode acquire-only
```

This produces:

- raw `.bin` files
- encoder data
- logs

but does not generate processed outputs.

---

## Multi-run acquisition only

```bash
./multi-run.sh 5 60 --mode acquire-only
```

---

# Running the Pipeline Manually

Although the recommended workflow is to use:

- `run-end-to-end.sh`
- `multi-run.sh`

it is also possible to execute each stage of the pipeline manually.

This is primarily useful for:

- debugging
- subsystem validation
- development work
- testing new processing behavior
- recovering partially completed runs

Manual operation requires the user to coordinate:

- motor control
- encoder logging
- camera acquisition
- processing
- plotting

individually.

---

# Manual Pipeline Overview

A fully manual observing run generally proceeds as:

```text
1. Start motor + encoder logger
2. Start camera acquisition
3. Stop acquisition manually
4. Move encoder file into exposure directory
5. Process raw exposures
6. Generate plots
7. Optionally create GIFs
```

---

# Step 1: Start Motor and Encoder Logging

The motor/encoder subsystem can be started manually using:

```bash
python3 motor/motor-spin-logger.py
```

This script:

- enables the motor
- starts motor rotation
- records encoder measurements
- saves timestamped encoder data

During operation, encoder counts should continuously change.

Typical console output:

```text
Count: 28589
Count: 28590
Count: 28591
```

---

## Stopping the motor logger

Use:

```text
Ctrl+C
```

to stop acquisition cleanly.

A successful shutdown should produce an encoder output file similar to:

```text
encoder_data_YYYYMMDD_HHMMSS.pkl
```

---

# Step 2: Start Continuous Camera Capture

In a separate terminal:

```bash
bash readout/continuous-capture.sh
```

This launches:

```text
camera/capture-continuous.out
```

through the higher-level wrapper script.

---

## Camera output behavior

The capture script creates an exposure directory such as:

```text
exposures-YYYYMMDD-HHMMSS-mmm/
```

with raw frames written into:

```text
raw/
```

Example:

```text
exposures-.../
└── raw/
    ├── exposure-....bin
    ├── exposure-....bin
    └── exposure-....bin
```

---

## Stopping camera acquisition

Use:

```text
Ctrl+C
```

A clean shutdown should print:

```text
Stopping capture...
Camera closed. Exiting.
```

---

# Step 3: Move Encoder Data Into the Exposure Folder

The encoder `.pkl` file is usually created in the repository root.

Move it into the corresponding exposure directory:

```bash
mv encoder_data_*.pkl exposures-.../
```

This keeps:

- raw exposures
- encoder measurements
- processed outputs

all grouped together.

---

# Step 4: Process Raw Exposures

Convert `.bin` files into FITS and preview images:

```bash
python3 readout/process-exposures-batch.py exposures-...
```

This stage generates:

- FITS files
- color preview PNGs
- green-channel PNGs

Outputs are written into:

```text
processed/
```

---

## Typical processed output structure

```text
processed/
├── fits/
├── color/
└── green/
```

---

# Step 5: Generate Plots

Run:

```bash
python3 readout/create-plot.py \
    exposures-... \
    exposures-.../encoder_data_....pkl
```

This script:

- loads processed FITS files
- loads encoder measurements
- matches timestamps
- computes intensity metrics
- converts counts to angle
- generates plots

---

## Plot outputs

Plots are written into:

```text
plots/
```

including:

```text
plots/
├── one_pixel/
├── ROI_sum/
├── ROI_average/
├── ROI_median/
└── roi_overlays/ (optional)
```

---

## Optional debug overlays

ROI overlays can be enabled with:

```bash
python3 readout/create-plot.py \
    --save-roi-overlays \
    exposures-... \
    exposures-.../encoder_data_....pkl
```

These overlays are useful for:

- debugging ROI detection
- verifying source tracking
- validating background masking

---

# Step 6: Create GIF Animations (Optional)

Generate animations from processed frames:

```bash
python3 readout/create-animation.py exposures-...
```

or from ROI overlays:

```bash
python3 readout/create-animation.py \
    --input-dir exposures-.../plots/roi_overlays \
    --output exposures-.../roi_tracking.gif
```

---

# Manual Workflow Notes

The manual workflow provides more control, but it also introduces more opportunities for mistakes.

Common manual-operation issues include:

- forgetting to move encoder data
- stopping camera and encoder at different times
- processing the wrong exposure directory
- mismatched encoder/exposure datasets
- interrupted acquisition leaving incomplete files

For most scientific operation, the automated wrappers are strongly recommended.

---

# Processing Existing Data

## Process a single exposure directory

```bash
./run-end-to-end.sh \
    --mode process-only \
    --exposure-dir ./saved-data/exposures-...
```

---

## Process an entire campaign

```bash
./multi-run.sh \
    --mode process-only \
    --campaign-dir ./campaign-...
```

---

# Running Long Sessions Remotely

Long observing sessions should generally be run inside:

- `tmux`
- `screen`
- `nohup`

to avoid accidental termination when SSH disconnects.

---

## Example using tmux

Create session:

```bash
tmux new -s polarimeter
```

Run pipeline:

```bash
./run-end-to-end.sh --config config.yml
```

Detach:

```text
Ctrl+b then d
```

Reconnect later:

```bash
tmux attach -t polarimeter
```

---

# Monitoring During Acquisition

Useful things to monitor:

- camera output messages
- encoder counts changing
- disk space
- generated exposure folders
- CPU/storage load during processing

---

## Checking exposure output live

Example:

```bash
watch ls exposures-.../raw | tail
```

---

# Verifying Successful Runs

After acquisition, verify:

- `.bin` files exist
- encoder `.pkl` exists
- FITS files were generated
- plots were generated
- logs contain no major failures

---

## Important outputs

Scientific outputs are typically found in:

```text
plots/
```

including:

- intensity vs encoder count
- intensity vs angle
- folded angle plots
- optional ROI overlays

---

# Optional GIF Generation

If enabled:

```yaml
make_roi_gif: 1
```

or via CLI:

```bash
--make-roi-gif 1
```

the pipeline may also generate:

- processed frame GIFs
- ROI tracking animations

These are useful for debugging and presentations.

---

# Common Operational Issues

## Camera not detected

Check:

- USB connection
- SDK installation
- permissions
- camera power state

---

## Encoder counts not changing

Check:

- encoder power
- serial interface
- motor rotation
- encoder configuration

---

## No plots generated

Check:

- encoder `.pkl` exists
- FITS files were created
- timestamps are valid

---

## Processing is very slow

Possible causes:

- GIF generation enabled
- large numbers of frames
- limited Raspberry Pi resources
- storage bottlenecks

---

# Recommended Workflow for Real Observations

For most observing sessions:

1. Use `multi-run.sh`
2. Run acquisition-only during data collection
3. Process later on more powerful hardware if needed
4. Archive campaign folders after validation

This generally provides the most reliable operational workflow.

---

# Related Pages

- [[01-System-Overview]]
- [[02-Pipeline-Architecture]]
- [[03-Repository-Structure]]
- [[04-Configuration-System]]
- [[06-Data-Products-and-Output-Structure]]
- [[07-Processing-and-Plotting]]
- [[08-Testing-and-Validation]]
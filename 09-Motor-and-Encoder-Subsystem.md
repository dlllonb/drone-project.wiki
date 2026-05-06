

# Motor and Encoder Subsystem

## Overview

The motor and encoder subsystem is responsible for:

- rotating the polarimeter optic assembly
- recording encoder position measurements
- timestamping encoder data
- synchronizing rotation information with camera exposures

This subsystem provides the angular reference needed for the scientific analysis pipeline.

Without encoder data, the system cannot determine the half-wave plate angle associated with each exposure.

---

# Scientific Role

The polarimeter measures intensity variations as the half-wave plate rotates.

To reconstruct polarization-dependent modulation, the pipeline must know:

- when each exposure occurred
- the corresponding encoder position
- the relative plate angle during acquisition

The motor subsystem creates controlled rotation.

The encoder subsystem records the corresponding angular state of the system.

---

# Subsystem Location

The subsystem is located in:

```text
ground/motor/
```

Main contents:

```text
motor/
├── motor-spin-logger.py
├── scripts/
│   ├── motor_control.sh
│   └── motor_test.sh
└── quad_enc/
    ├── record-encoder-data.c
    └── Makefile
```

---

# Main Components

## `motor-spin-logger.py`

This is the primary high-level motor/encoder control script used during observing runs.

Responsibilities include:

- starting the motor
- enabling motor output
- launching encoder logging
- coordinating acquisition timing
- handling shutdown cleanly
- saving encoder output

This script is normally launched automatically through:

```bash
./run-end-to-end.sh
```

rather than run manually.

---

## `record-encoder-data.c`

This C program performs low-level communication with the quadrature encoder.

Responsibilities include:

- opening the serial interface
- configuring encoder registers
- reading streamed encoder counts
- timestamping measurements
- saving encoder time series data

This program is primarily a low-level hardware interface and is not usually run directly by users.

---

## `motor_control.sh`

This helper script sends direct motor control commands.

Typical operations include:

- enable
- disable
- start
- stop
- speed control

It is primarily used internally by:

```text
motor-spin-logger.py
```

---

## `motor_test.sh`

This script provides a simple hardware sanity test for the motor subsystem.

It is useful for:

- verifying that the motor spins
- confirming pigpio functionality
- validating GPIO communication
- checking that the motor driver responds

This script is also included in the integration test suite.

---

# Hardware Dependencies

The subsystem depends on:

- Raspberry Pi GPIO support
- pigpio / pigpiod
- motor driver hardware
- quadrature encoder hardware
- serial encoder interface
- connected motor power

---

# pigpiod Requirement

The motor control stack depends on:

```text
pigpiod
```

The daemon must be running before motor control commands will function correctly.

Check status:

```bash
sudo systemctl status pigpiod
```

Start manually if needed:

```bash
sudo pigpiod
```

Many scripts automatically check or start the daemon during execution.

---

# Encoder Data Output

The encoder logger produces timestamped encoder files such as:

```text
encoder_data_YYYYMMDD_HHMMSS.pkl
```

Example:

```text
encoder_data_20260504_180219.pkl
```

These files contain:

- encoder counts
- timestamps
- synchronized acquisition data

---

# Why Encoder Data Matters

The scientific analysis pipeline later uses the encoder data to:

1. match exposures to encoder timestamps
2. determine the closest encoder sample
3. convert counts into plate angle
4. generate intensity-vs-angle plots
5. fit polarization modulation curves

Without valid encoder data, the image data alone is not scientifically useful.

---

# Typical Acquisition Workflow

During a standard observing run:

```text
Motor starts spinning
        ↓
Encoder logger begins recording
        ↓
Camera exposures are captured
        ↓
Encoder counts continuously recorded
        ↓
Acquisition ends
        ↓
Encoder file saved
```

The encoder file is later moved into the exposure directory.

---

# Continuous Count Behavior

The encoder may operate in one of two modes:

## Continuous counting

Counts increase indefinitely:

```text
0 → 1 → 2 → 3 → ...
```

This is the preferred mode for the current pipeline.

---

## Modulo / wrapping behavior

Counts wrap after reaching a maximum value:

```text
399 → 0 → 1 → 2
```

Earlier versions of the pipeline required wraparound correction logic.

The current system is configured for continuously increasing counts to simplify downstream analysis.

---

# Running the Motor Subsystem Manually

## Run motor logger directly

From `ground/`:

```bash
python3 motor/motor-spin-logger.py
```

This launches:

- motor control
- encoder logging
- timestamp recording

---

## Run motor hardware test

```bash
bash motor/scripts/motor_test.sh
```

This is useful for quick hardware validation.

---

## Direct motor control

Examples:

```bash
bash motor/scripts/motor_control.sh enable
```

```bash
bash motor/scripts/motor_control.sh stop
```

---

# Integration With the Pipeline

The motor subsystem feeds directly into:

```text
encoder_data_*.pkl
        ↓
create-plot.py
        ↓
angle reconstruction
        ↓
polarization analysis
```

The motor subsystem itself does not perform scientific fitting.

Its purpose is to provide reliable synchronized rotational reference data.

---

# Synchronization With Camera Data

The pipeline synchronizes camera exposures and encoder data using timestamps.

For each exposure:

```text
exposure timestamp
        ↓
nearest encoder timestamp
        ↓
encoder count
        ↓
plate angle
```

This synchronization step is one of the most important parts of the overall analysis pipeline.

---

# Counts Per Revolution

The plotting pipeline converts encoder counts into angle using:

```text
counts_per_rev
```

configured in:

```text
config.yml
```

Example:

```yaml
counts_per_rev: 2400
```

Incorrect values will distort angle reconstruction and folded modulation plots.

---

# Typical Failure Modes

## Motor does not spin

Possible causes:

- pigpiod not running
- GPIO issue
- motor driver disconnected
- insufficient power
- incorrect permissions

---

## Encoder count does not change

Possible causes:

- encoder disconnected
- serial interface issue
- motor spinning independently of encoder shaft
- encoder power disabled
- register configuration incorrect

---

## Encoder count wraps unexpectedly

Possible causes:

- encoder configured for modulo counting
- register configuration mismatch
- firmware behavior differences

---

## Encoder file missing after acquisition

Possible causes:

- logger terminated early
- acquisition interrupted
- save operation failed
- permissions issue

---

## Angle plots look incorrect

Possible causes:

- incorrect counts-per-revolution
- timestamp synchronization issues
- wrapped encoder counts
- missing encoder samples
- time offset mismatch

---

# Recommended Testing

The repository includes several tests for the motor and encoder subsystem.

These include:

- motor control script sanity test
- encoder + motor integration test
- encoder timestamp monotonicity test
- encoder linearity test
- end-to-end synchronization tests

Run tests from:

```bash
ground/test/
```

---

# Hardware Setup Notes

This repository assumes the physical hardware has already been assembled and wired.

For hardware setup details, see:

```text
Baker (2024)
https://doi.org/10.18130/04rq-2w36
```

Additional documentation may also be provided in:

```text
Bass et al. (in preparation)
```

---

# Best Practices

- Verify pigpiod before acquisition
- Test motor motion before long runs
- Validate encoder count behavior before observing
- Keep encoder `.pkl` files with exposure data
- Avoid interrupting acquisition mid-run
- Use integration tests after hardware or firmware changes
- Confirm counts increase continuously before science observations

---

# Related Pages

- [[05-Running-an-Observation]]
- [[06-Single-Run-Workflow]]
- [[07-Multi-Run-Campaigns]]
- [[08-Camera-Subsystem]]
- [[10-Readout-and-Analysis]]
- [[11-Testing]]
- [[12-Output-Data-Products]]
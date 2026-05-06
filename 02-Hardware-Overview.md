# Hardware Overview

## Overview

The drone polarimeter ground system combines several hardware components into a synchronized acquisition and analysis pipeline.

The major hardware elements are:

- Raspberry Pi control computer
- ZWO ASI178 camera
- motor controller and drive system
- quadrature encoder
- rotating optical assembly / half-wave plate

The software pipeline coordinates these components to produce synchronized image and encoder datasets suitable for polarization analysis.

This page provides a high-level overview of the hardware architecture and how the software interfaces with each subsystem.

Detailed mechanical and electrical assembly information should follow:

- Baker (2024): https://doi.org/10.18130/04rq-2w36
- Bass et al. (in preparation)

---

## System-Level Concept

At a high level, the instrument operates as follows:

```text
Motor rotates optical assembly
             |
             v
Quadrature encoder records angular position
             |
             v
Camera records exposures during rotation
             |
             v
Software synchronizes image timestamps
with encoder timestamps
             |
             v
Intensity-vs-angle analysis is generated
```

The key scientific requirement is that the camera exposures and encoder measurements remain synchronized closely enough to reconstruct signal intensity as a function of rotation angle.

---

## Raspberry Pi Control Computer

The Raspberry Pi acts as the primary control computer for the instrument.

It is responsible for:

- running acquisition scripts
- controlling the motor subsystem
- communicating with the encoder hardware
- controlling camera acquisition
- storing raw and processed data
- launching analysis and plotting scripts

The software stack is designed primarily around a Linux-based Raspberry Pi environment.

### Typical responsibilities during a run

During a standard observing session, the Raspberry Pi:

1. starts the motor subsystem
2. starts encoder logging
3. launches camera acquisition
4. saves image and encoder data
5. optionally processes data immediately after acquisition

The Raspberry Pi therefore acts as the orchestration layer tying all hardware together.

---

## ZWO ASI178 Camera

The primary detector used in the system is the
ZWO ASI178.

The camera subsystem is responsible for:

- collecting exposures
- saving raw image frames
- supporting continuous acquisition during rotation

The software interfaces with the camera through the ZWO ASI SDK using custom C++ acquisition programs.

### Acquisition Modes

Two primary acquisition modes are supported:

#### Single exposure

Used for:

- debugging
- connectivity testing
- exposure validation

#### Continuous acquisition

Used during observing runs.

Frames are continuously written as raw `.bin` files while the motor and encoder systems are operating.

---

## Raw Image Data

The camera writes raw sensor frames as .bin files.

These files are intentionally lightweight and fast to write during acquisition.

The downstream pipeline later converts them into:

- FITS files
- PNG previews
- analysis products

### Expected Frame Dimensions

The current processing pipeline assumes:

```text
Width  = 3096
Height = 2080
```

If camera settings or output modes change, downstream processing scripts may also need to be updated.

---

## Motor Subsystem

The motor subsystem rotates the optical assembly during acquisition.

Its responsibilities include:

- spinning the half-wave plate assembly
- maintaining stable rotation
- supporting repeated acquisition runs

The software interfaces with the motor through:

- GPIO control
- shell scripts
- pigpio/pigpiod

### Motor Control Stack

The software motor stack includes:

```text
motor/scripts/motor_control.sh
motor/motor-spin-logger.py
```

The high-level acquisition scripts normally control the motor automatically.

---

## pigpio / pigpiod

Motor control depends on the Raspberry Pi GPIO daemon:

```text
pigpiod
```

The daemon must be active before the motor subsystem will function correctly.

Typical check:

```bash
sudo systemctl status pigpiod
```

Start manually if needed:

```bash
sudo pigpiod
```

Some scripts automatically verify or start the daemon.

---

## Quadrature Encoder

The quadrature encoder measures rotational position during acquisition.

This subsystem is critical because polarization analysis depends on associating each exposure with a corresponding rotation angle.

### Responsibilities

The encoder subsystem:

- reads encoder counts
- timestamps measurements
- records count-vs-time data
- saves encoder outputs as `.pkl` files

### Encoder Software Components

Main components:

```text
motor/quad_enc/record-encoder-data.c
motor/motor-spin-logger.py
```

The encoder logger is normally launched automatically during acquisition.

---

## Encoder Output Data

Encoder measurements are typically written as:

```text
encoder_data_YYYYMMDD_HHMMSS.pkl
```

These files contain:

- timestamps
- encoder counts
- derived angle information

The downstream analysis pipeline later matches camera exposures to the nearest encoder timestamp.

---

## Encoder Behavior

Depending on hardware configuration, encoder counts may operate in either:

- continuously increasing mode
- modulo-wrapping mode

The current pipeline is designed around continuously increasing counts.

If encoder wrapping is enabled accidentally, angle reconstruction and plotting behavior may become incorrect unless special handling is added.

---

## Rotating Optical Assembly

The optical subsystem contains a rotating optical element, typically a:

```text
half-wave plate
```

As the optic rotates, the measured intensity changes periodically with angle.

The software pipeline reconstructs this behavior by combining:

- exposure intensity measurements
- encoder-derived angle information

The result is an intensity-versus-angle dataset suitable for polarization analysis.

---

## Hardware-to-Software Data Flow

The full hardware/software chain is:

```text
Rotating optic
      |
      v
Motor subsystem
      |
      v
Encoder measurements -------------------
                                        |
                                        v
                                 Timestamp matching
                                        ^
                                        |
Camera exposures --> raw .bin files ----
                                        |
                                        v
                             FITS + plotting pipeline
                                        |
                                        v
                          Intensity-vs-angle analysis
```

---

## Typical Acquisition Sequence

A standard observing run proceeds approximately as follows:

### 1. Start motor rotation

The motor subsystem begins rotating the optical assembly.

### 2. Start encoder logging

Encoder counts are recorded continuously.

### 3. Start camera acquisition

The camera captures a sequence of exposures.

### 4. Save raw outputs

The system records:

- raw `.bin` image files
- encoder `.pkl` files
- logs and configuration snapshots

### 5. Process data

The readout pipeline converts raw data into:

- FITS files
- preview images
- intensity-vs-angle plots
- fit logs
- optional animations

---

## Hardware Assumptions and Limitations

The current software assumes:

- a Linux-based Raspberry Pi environment
- compatible GPIO support
- a working ZWO ASI SDK installation
- the expected encoder serial interface
- fixed camera dimensions and Bayer assumptions

The system should therefore be viewed as:

```text
hardware-coupled scientific instrumentation software
```

rather than a completely hardware-independent software package.

---

## Recommended Next Reading

Continue with:

- [[03-Pipeline-Architecture]]
- [[04-Configuration-System]]
- [[05-Running-an-Observation]]

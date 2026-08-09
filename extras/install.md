# ML_SynthTools_Lib Installation Guide

This document outlines the steps required to install the **ML_SynthTools_Lib** library on different platforms, including **Windows**, **Ubuntu**, and **PlatformIO**.

---

## Table of Contents
1. [Installation on Arduino IDE (Windows)](#installation-on-arduino-ide-windows)
2. [Installation on Arduino IDE (Ubuntu)](#installation-on-arduino-ide-ubuntu)
3. [Installation via PlatformIO](#installation-via-platformio)
4. [RP2040 / RP2350 (Raspberry Pi Pico / Pico 2) board core](#rp2040--rp2350-raspberry-pi-pico--pico-2-board-core)
5. [Troubleshooting](#troubleshooting)

---

## Installation on Arduino IDE (Windows)

### Step 1: Download and Install Arduino IDE
- Visit the [Arduino website](https://www.arduino.cc/en/software) and download the latest version of the Arduino IDE.
- Follow the instructions to install it on your Windows system.

### Step 2: Download ML_SynthTools_Lib Library
- Navigate to the **ML_SynthTools_Lib** GitHub repository: [ML_SynthTools_Lib](https://github.com/marcel-licence/ML_SynthTools_Lib).
- Click the green **Code** button and select **Download ZIP**.

### Step 3: Install the Library in Arduino IDE
- Open the Arduino IDE.
- Go to `Sketch` -> `Include Library` -> `Add .ZIP Library...`.
- Browse and select the **ML_SynthTools_Lib** ZIP file you just downloaded.
- The library will be installed automatically.

### Step 4: Verify the Installation
- Go to `Sketch` -> `Include Library`. You should see **ML_SynthTools_Lib** listed under **Contributed Libraries**.

### Step 5: Install **ML_SynthTools**
- Navigate to the **ML_SynthTools** GitHub repository: [ML_SynthTools](https://github.com/marcel-licence/ML_SynthTools)
  and follow the instructions

---

## Installation on Arduino IDE (Ubuntu)

### Step 1: Install Arduino IDE
- Open a terminal and run the following commands to install Arduino IDE:

  ```bash
  sudo apt update
  sudo apt install arduino

### Step 2: Download ML_SynthTools_Lib Library

You can either clone the repository or download the ZIP file:

- To clone the **ML_SynthTools_Lib** repository using Git, open a terminal and run the following command:

```bash
git clone https://github.com/marcel-licence/ML_SynthTools_Lib.git
```

- Alternatively, download the ZIP from the GitHub page and extract it.

### Step 3: Install the Library in Arduino IDE

- Copy the **ML_SynthTools_Lib** folder to your Arduino libraries directory:

```bash
cp -r ML_SynthTools_Lib ~/Arduino/libraries/
```

### Step 4: Verify the Installation
- Go to `Sketch` -> `Include Library`. You should see **ML_SynthTools_Lib** listed under **Contributed Libraries**.

### Step 5: Install **ML_SynthTools**
- Navigate to the **ML_SynthTools** GitHub repository: [ML_SynthTools](https://github.com/marcel-licence/ML_SynthTools)
  and follow the instructions

---

## Installation via PlatformIO

todo

## RP2040 / RP2350 (Raspberry Pi Pico / Pico 2) board core

ML_SynthTools_Lib ships precompiled binaries for RP2040 and RP2350
(`libML_SynthTools_RP2040.a`, `libML_SynthTools_RP2350.a`), but you still need
the board core installed before they will link:

1. In Arduino IDE `Preferences`, add this Additional Boards Manager URL:
   ```
   https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json
   ```
2. Install **"Raspberry Pi Pico/RP2040"** (by Earle F. Philhower, III) from
   `Tools` -> `Board` -> `Boards Manager`.

For a full walkthrough (board settings, wiring, uploading sample data, etc.)
tailored to the sampler example project, see
[ml_synth_sampler_example/doc/rp2040_arduino_ide_setup.md](https://github.com/marcel-licence/ml_synth_sampler_example/blob/main/doc/rp2040_arduino_ide_setup.md).

## Troubleshooting

todo


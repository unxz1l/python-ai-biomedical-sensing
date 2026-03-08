# Python × AI Biomedical Sensing — VS Code / Cursor Edition

Ditch Thonny. Develop ESP32 MicroPython projects with **VS Code**, **Cursor**, or any editor you like.

This repo documents my journey through the **FLAG'S 創客·自造者工作坊 — Python×AI 生醫感測健康大應用** maker kit (FM636A, by 施威銘研究室), with original lab code, my own extensions, and notes on what I learned along the way.

> Book: FLAG'S Python×AI 生醫感測健康大應用 · ISBN: 4712946750937 · [Official support page](https://hackmd.io/@flagmaker/S11TMSPHj)

## Hardware

- **FM636A** ESP32 development board
- MAX30102 heart-rate / SpO2 sensor
- GSR (Galvanic Skin Response) sensor
- ECG sensor module
- Respiration sensor
- Temperature sensor (NTC thermistor via ADC)

## Kit Overview

| Lab | Chapter | Topic | Sensors / Concepts |
|-----|---------|-------|--------------------|
| 01 | CH02 | LED Blink | GPIO output, `Pin`, `time` |
| 02–03 | CH03 | GSR & Lie Detector | ADC input, Web Server |
| 04–05 | CH04 | Blood Oxygen (SpO2) | MAX30102, I2C, Web Server |
| 06–07 | CH05 | PPG Signal | IIR filter, DC extraction |
| 08–09 | CH06 | ECG Signal | ADC sampling, peak detection |
| 10–11 | CH07 | Respiration | ADC, breathing rate |
| 12–14 | CH09 | Temperature Prediction | ML model on ESP32 |
| 15–16 | CH10 | Blood Pressure (PWTT) | PPG + ECG fusion, ML |
| 17–18 | CH11 | PPG Classification | Data collection, ML inference |

## Setup (No Thonny Required)

### Prerequisites

- Python 3.x installed on your machine
- USB driver for your board (CP210x or CH340 — depends on your board's USB chip)

### 1. Install mpremote

```bash
pip3 install mpremote
```

[mpremote](https://docs.micropython.org/en/latest/reference/mpremote.html) is the official MicroPython CLI tool for talking to your board.

### 2. Find your board

```bash
# macOS
ls /dev/cu.usb*

# Linux
ls /dev/ttyUSB* /dev/ttyACM*

# Windows (PowerShell)
Get-WMIObject Win32_SerialPort | Select-Object DeviceID, Description
```

You should see something like `/dev/cu.usbserial-2130`.

### 3. Connect & test

```bash
mpremote connect /dev/cu.usbserial-XXXX repl
```

You'll see the MicroPython `>>>` prompt. Type `print("hello")` to verify. Press `Ctrl+]` to exit.

### 4. Run a lab

```bash
mpremote connect /dev/cu.usbserial-XXXX run lab01-led-blink/lab01_original.py
```

### 5. Stop a running program

If your program has an infinite loop (most labs do), `Ctrl+C` in the terminal only kills the local `mpremote` process — the ESP32 keeps running. To actually stop it:

```bash
mpremote connect /dev/cu.usbserial-XXXX
```

Then press `Ctrl+C` inside the REPL to interrupt the program. You'll see `>>>` when it stops. Press `Ctrl+]` to exit.

### 6. Upload modules to the board

Some labs need helper modules (e.g., `max30102.py`, `pulse_oximeter.py`). Upload them once:

```bash
mpremote connect /dev/cu.usbserial-XXXX cp max30102.py :
mpremote connect /dev/cu.usbserial-XXXX cp pulse_oximeter.py :
```

The `:` means the root of the ESP32's filesystem.

## Repo Structure

```
FM636A-labs/
├── README.md              ← you are here
├── lab01-led-blink/
│   ├── lab01_original.py  ← original kit code
│   ├── lab01_extended.py  ← my extensions
│   └── README.md          ← what I learned & changed
├── lab02-.../
│   └── ...
└── modules/               ← shared MicroPython modules
```

## Quick Reference

| Command | What it does |
|---------|-------------|
| `mpremote connect <port> repl` | Open interactive REPL |
| `mpremote connect <port> run file.py` | Run a script on the board |
| `mpremote connect <port> cp file.py :` | Upload a file to the board |
| `mpremote connect <port> ls :` | List files on the board |
| `mpremote connect <port> rm :file.py` | Delete a file from the board |

## Tips

- **Active-low LED**: On this board, `led.value(0)` = ON, `led.value(1)` = OFF. The LED circuit is wired active-low.
- **Firmware**: The kit ships with MicroPython v1.16 for ESP32. The firmware binary is in the original kit files if you need to reflash.
- **Wi-Fi labs**: Labs with web servers (03, 05, 07, 09, 11) require you to edit the Wi-Fi SSID and password in the script before running.

## License

Original lab code is from the FM636A kit by Flag Publishing. My extensions and notes are MIT licensed.

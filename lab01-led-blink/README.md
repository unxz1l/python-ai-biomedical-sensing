# Lab 01 — LED Blink

The "Hello World" of hardware: make an LED blink on and off.

## What I Learned

- **GPIO output**: `Pin(5, Pin.OUT)` configures GPIO pin 5 as an output.
- **Active-low wiring**: This board's LED is active-low, so `value(0)` turns it ON and `value(1)` turns it OFF. Current flows when the pin is pulled low.
- **Infinite loops**: `while True` keeps the program running. Without it, the script exits and the LED stays in its last state.

## How to Run

```bash
mpremote connect /dev/cu.usbserial-XXXX run lab01_original.py
```

To stop: connect via `mpremote connect <port>`, then press `Ctrl+C`.

## Files

- `lab01_original.py` — Original kit code: LED blinks at 0.5s intervals.

## Extension Ideas

- Morse code: blink SOS (· · · — — — · · ·) with different on/off durations
- Asymmetric rhythm: long on + short off for a "breathing" effect
- Multi-LED: control multiple GPIO pins in sequence
- Button control: use `Pin.IN` to toggle the LED with a physical button

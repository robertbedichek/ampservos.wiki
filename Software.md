# Software

[`ampservos.py`](https://github.com/robertbedichek/ampservos/blob/main/ampservos.py) drives the servos through the Phidget22 library.

## Controller

Set `CONTROLLER` at the top of the script:

| Value | Hardware | Servo power |
|---|---|---|
| `"RCC1000"` | 16-channel RC servo Phidget on a VINT hub | 6 V |
| `"1061"` | Older 8-motor PhidgetAdvancedServo on USB | Fixed at 5 V |

| Channel | Knob |
|---|---|
| 0 | Treble |
| 1 | Mid |
| 2 | Bass |
| 3 | Reverb |

## Calibrate first

These servos have far more torque than the pots need, and driving one into a pot's end stop can stall the servo or strip the pot. Calibrate each channel before setting any knobs:

```
pip install -r requirements.txt
./ampservos.py --calibrate treble
```

Then jog the servo with these commands:

| Command | Action |
|---|---|
| A number | Go to that pulse width in µs |
| `+N` or `-N` | Jog by N µs |
| `lo` | Record the current position as knob 0 |
| `hi` | Record the current position as knob 10 |
| `q` | Save and quit |

Record both positions a few degrees inside the end stops. The results go in `calibration.json`, which isn't committed because it belongs to one rig.

## Setting knobs

Values use the 0–10 scale printed on the amp:

```
./ampservos.py treble=6 mid=4.5 bass=7 reverb=2
./ampservos.py --park    # all knobs to 5
```

## Why the servos are released

Each servo engages only while it moves, then settles for 0.3 s and is released. The pot's friction holds the setting, so the amp doesn't pick up PWM noise or the sound of a servo hunting. Movement is limited to 90°/s.

## Wiring

Route the servo wiring away from the input jack and out the back. The rig makes no electrical connection to the amp, and the plastic couplers isolate the pot shafts. Keep it that way.

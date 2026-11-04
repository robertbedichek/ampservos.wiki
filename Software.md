# Software

[`ampservos.py`](https://github.com/robertbedichek/ampservos/blob/main/ampservos.py) drives the servos through the Phidget22 library.

## Controller

This rig is run by a Linux server, connected directly by USB to an 8-channel Phidgets 1061. It doesn't use a VINT hub.

The script's default is the RCC1000, so set `CONTROLLER = "1061"` at the top of the script to match this rig:

| Value | Hardware | Board power input | Power to the servos |
|---|---|---|---|
| `"1061"` | 8-motor PhidgetAdvancedServo on USB; used on this rig | 6–15 VDC; this rig uses 12 V | 5 V, from the board's regulator |
| `"RCC1000"` | 16-channel RC servo Phidget on a VINT hub; supported, but not used on this rig | See its spec page | 6 V, set by the script |

Don't run the 1061 from a 5 V supply. That's below its 6 V minimum input.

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

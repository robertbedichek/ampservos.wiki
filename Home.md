# ampservos

Four hobby servos that let a computer set the **Treble, Mid, Bass and Reverb** knobs on a Carr Super Bee guitar amp. The rig sits on the pots' mounting nuts, needs no drilling or changes to the amp, and lifts off without tools.

![The rig on the amp, with four labeled goBILDA servos over the Treble, Mid, Bass and Reverb pots](images/rig-on-amp.jpg)

*The rig on the amp. The other controls keep their original knobs.*

![The amp's control panel](https://raw.githubusercontent.com/robertbedichek/ampservos/main/docs/amp_panel.jpeg)

![The frame with four labeled goBILDA servos and a Phidgets 1061 board](images/rig-gobilda-servos.jpg)

*The finished frame off the amp, with four goBILDA servos labeled by knob and controller channel.*

## How it fits together

| From the amp up | What it does |
|---|---|
| **Nut collars** | Printed sleeves that sit on each pot's nut and washer and locate the frame |
| **Pot hubs** | Replace the original knobs and grip the 1/4" shafts with set screws |
| **Middle discs** | Loose pieces that let the servo and pot be slightly out of line |
| **Servo hubs** | Screw to the servo horns and turn the discs |
| **Frame** | One printed bridge that holds the four servos and the controller board |
| **Servos and controller** | Turn the knobs under the control of `ampservos.py`, on a Linux server connected by USB to a Phidgets 1061 |

## Pages

- [[Couplers]]: how the three-piece couplers work
- [[Frame and Collars]]: how the frame locates on the amp
- [[Building It]]: printing, inserts and assembly
- [[Software]]: wiring, calibration and setting knobs
- [[Removing and Refitting]]: taking the rig off the amp
- [[Design Notes]]: why it's built this way

The [README](https://github.com/robertbedichek/ampservos#readme) has the full parts list and slicer commands. The OpenSCAD model is [`amp_servo_mount.scad`](https://github.com/robertbedichek/ampservos/blob/main/amp_servo_mount.scad).

## Status

The full frame, couplers and collars have been printed in PETG, the goBILDA servos are installed, and the rig has been calibrated. The dimensions are measured from one amp, so measure yours before printing anything for a different one.

## License

[MIT](https://github.com/robertbedichek/ampservos/blob/main/LICENSE)

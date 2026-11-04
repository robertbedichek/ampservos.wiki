# Building It

See the [README's parts list](https://github.com/robertbedichek/ampservos#parts-list) for what to buy. This rig uses the 1061 listed there as the alternative, so it needs no RCC1000, VINT hub or VINT cable.

## 1. Measure your amp

Set the `MEASURE` values at the top of `amp_servo_mount.scad`: shaft spacing, nut size, and shaft and bushing heights. The defaults fit the one amp this was built for.

## 2. Print test pieces

`part="coupon"` takes about an hour and has five insert holes from 3.7 to 4.1 mm, plus one collar. Use it to choose `insert_d` and to check the collar on a pot nut. A 3.9 mm hole worked for M3 inserts in PETG on a Prusa MK3S.

`part="test_station"` is a single tube cut from the frame, for checking the fit before committing to the full print.

## 3. Print the parts

Use **PETG or ASA**, not PLA, because the top of a tube amp gets warm.

`plates/ampservo-plate.3mf` has everything on one MK3S plate: the frame at 40% infill, and four coupler sets and four collars at 100%. It takes about 14 hours and 150 g.

![The finished print on the bed: frame, four collars and twelve coupler pieces](images/print-on-bed.jpg)

## 4. Set the heat-set inserts

| Where | Insert | Quantity |
|---|---|---|
| Frame top face, servo ears | M3 × 4 | 16 |
| Pot hubs, set screws | M3 × 4 | 8 |
| Board shelf top face | M3 × 5 | 4 |

Use light heat and pressure. Threading an M3 bolt into the insert while it's still warm helps square it to the surface. Press the hub inserts down to the step, 1.5 mm below the surface.

## 5. Fit the collars and pot hubs

1. Pull the original knobs off the Treble, Mid, Bass and Reverb pots.
2. Press a collar onto each nut and washer.
3. Turn each pot fully counterclockwise.
4. Put a pot hub on the shaft, with its pointer where the original knob pointed at 0.
5. Tighten both set screws. It's easier to do this with the frame off.

## 6. Mount the servos

1. Fit the 19.8 mm aluminum horn to each servo.
2. Fix each servo hub to its horn with two M3 × 6 button-head screws.
3. Bolt each servo into the frame with four M3 × 8 bolts and washers.

The 25-tooth spline lets a horn sit only in 14.4° steps, so it won't line up exactly. Calibration takes up the difference, but get it as close to matching as you can so the servo's range covers the pot's.

![Four servos bolted into the frame and wired to the controller](images/rig-gobilda-servos.jpg)

## 7. Mount the controller

Bolt the 1061 to the shelf with four M3 × 12 bolts through its 5 mm spacers.

## 8. Put it on the amp

Follow the refitting steps in [[Removing and Refitting]], then [[calibrate|Software]] before commanding any knob positions.

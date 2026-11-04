# Design Notes

## Servos, not steppers

The goBILDA 2000-series servo in servo mode covers 300° over 500–2500 µs, which matches the pots' 300° travel. It knows its absolute position, so there's no homing routine that would run a pot into its stop.

Buy the 300° **2000-0025-0002**, not the 5-turn 2000-0025-0502, which spreads about 1800° over the same pulses.

## Oldham couplers, not rigid ones

A rigid coupler would turn any printing or mounting error into a sideways load on the pot shaft. The Oldham design absorbs that error, at the cost of a little free play. See [[Couplers]].

## Straight bores and collars

An early version located the frame with nut-shaped pockets in the tube bottoms. Those pockets were 15.3 mm across, too narrow for the 22 mm pot hub, so removing the frame meant undoing set screws or servo bolts. The fix was to run the tube bore straight through at 24 mm and move the nut locating into separate collars, which stay on the amp.

## Heat-set inserts

Brass inserts replaced captive nuts and direct threading in the servo ears and pot hubs. They give stronger threads that survive repeated assembly, and they're more compact than a nut.

## Measured changes

A fit check on the printed frame led to these changes:

- The Reverb pot turned out to be 3.1 mm farther from Bass than the others are spaced, so the spacing became uneven.
- A washer under each nut needed a recess in the collar.
- The board moved to the top of the shelf because it didn't fit upside down.
- The shelf was shortened by 5 mm because it hit the amp's handle.
- The ridge was added for stiffness.

## Printing

Early test prints had rough spans where long bridges crossed the openings. Opening the servo cutouts straight into the set-screw slots removed the long bridges, and teardrop slot ends keep the remaining overhangs printable without supports.

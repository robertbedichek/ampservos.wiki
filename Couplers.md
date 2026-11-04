# Couplers

Each knob uses a three-piece **Oldham coupling**. It passes rotation from the servo to the pot even if the two aren't perfectly in line, without pushing the pot shaft sideways.

![Pot hub, middle disc and servo hub](https://raw.githubusercontent.com/robertbedichek/ampservos/main/docs/coupler_set.png)

## The three pieces

All three are 22 mm across. From the panel upward:

1. **Pot hub.** This stays on the 1/4" shaft, held by two M3 × 6 set screws in brass inserts, 90° apart. The bore is 10 mm deep. A tongue runs across the top, and a groove down the side works as the knob's pointer.
2. **Middle disc.** This loose piece is 7.5 mm thick, with a slot across each face. The slots are at 90° to each other.
3. **Servo hub.** Two M3 × 6 button-head screws fix this to the aluminum servo horn, and a recess clears the horn's center screw. Its tongue points down, at 90° to the pot hub's tongue.

## How it works

- **Turning:** the servo hub's tongue turns the disc, and the disc turns the pot hub's tongue.
- **Misalignment:** each tongue can slide along its slot. Because the slots are at right angles, the disc can shift in any sideways direction, and an off-center servo doesn't side-load the pot.
- **Height:** the pieces sit 0.4 mm apart along the shaft, so they don't bind vertically.

## Why the tongues are off-center

Each tongue sits 1.2 mm off the center line, so each joint fits only one way round. A coupler can't be assembled a half-turn out, which could drive a servo into the pot's end stop.

## Free play

Each 4 mm tongue runs in a 4.5 mm slot, which leaves 0.25 mm of clearance per side so it can slide. This should give roughly a degree of free play per joint. That's an estimate, not a measurement. It would appear as a small dead zone when a servo reverses, so approach a setting from the same direction if repeatability matters.

## Printing

Print the couplers at 100% infill so the hub inserts sit in solid plastic.

| Fasteners | Quantity for four knobs |
|---|---|
| M3 × 4 heat-set inserts, in the pot hubs | 8 |
| M3 × 6 cup-point set screws | 8 |
| M3 × 6 button-head screws, hub to horn | 8 |

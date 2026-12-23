# Engineering spec: fixed-arm prototype

**Status: concept, never built. Do not build or power it until the open hazards below are dealt with and someone qualified has checked the design.**

Figures come from the 3D model or from hand estimates, as marked. `~` means an estimated weight.

## Overview

- Four-motor solar drone with fixed arms, 336 mm across with its petals open.
- The motors hang under the arms, so the four petals can fold up around the shell for flight.
- Expected weight is about 298 g. Real builds usually come out heavier, so plan for 320 g or more.
- The petals open for charging (0 degrees) and close for flying (90 degrees).

## Materials

| Filament | Stiffness, dry to wet | Strength between layers, dry to wet | Role here |
|---|---|---|---|
| PA12-CF | 3.3 to 3.1 GPa | 52 to 42 MPa | Hub, mounts, legs and petals: keeps its stiffness when damp |
| PA6-CF | 8.6 to 2.5 GPa | 54 to 25.5 MPa | Not used: loses about 70% of its stiffness when wet |
| PA612-CF | 4.0 GPa (probably wet) | 35.6 MPa | Possible stiffer hub |
| PET-CF | 5.5 GPa (probably wet) | 27.9 MPa | Stiff flat parts, but more brittle |
| LW-ASA, foamed | low | low | Dome and belly. Foams to about 0.43 g/cm³; the model uses 0.50 |

- **Arms are bought carbon tube.** A 5 x 3 mm tube bends about 0.14 mm at 1.8 N over 90 mm, against about 1 mm for an 8 mm printed PA12-CF tube (hand estimate).
- **Avoid foamed PLA for the shell.** It starts softening near 55 °C.
- **Carbon-filled plastic can weaken radio signals,** so the GPS sits under the carbon-free dome.
- **Dome and belly weights depend on foaming.** They total ~22.5 g foamed. Printed without foaming they would take about 48 g.

Sources:

- PA12-CF: https://polymaker.com/wp-content/uploads/lana-downloads/PolyMide_PA12_CF_TDS_V5.4.pdf
- PA6-CF: https://polymaker.com/wp-content/uploads/lana-downloads/PolyMide_PA6_CF_TDS_V5.4.pdf
- PA612-CF and PET-CF: https://fiberon.polymaker.com/material-comparison/
- LW-ASA: https://colorfabb.com/3d-printing-lightweight-asa-parts
- LW-PLA softening: https://www.directindustry.com/prod/colorfabb/product-196781-2383326.html

## Parts and weights

| Part | Qty | Total weight | Made | Use |
|---|---|---|---|---|
| Hub | 1 | ~28.8 g | 3D print | Holds everything together: arms, petals, legs and boards fix to it |
| Arm tube | 4 | 6.5 g | buy and cut | Carries a motor; stiffer than a printed arm |
| Motor mount | 4 | ~6.9 g | 3D print | Joins a motor to its arm |
| Leg | 4 | ~7.5 g | 3D print | Keeps the propellers off the ground |
| Motor | 4 | 37.4 g | buy | Turns a propeller |
| Propeller | 4 | 6.4 g | buy | Lifts the robot; two turn each way |
| Flight board | 1 | 4.9 g | buy | Balances the robot and drives the motors |
| Petal frame | 4 | ~25.2 g | 3D print | Holds solar cells and folds up for flight |
| Solar cell panel | 4 | ~21.2 g | buy and cut | Charges the battery; about 8 W in all in full sun |
| Petal servo | 4 | ~9.2 g | buy | Opens and closes a petal |
| Servo horn | 4 | ~0.8 g | buy | Keys the servo to the petal |
| Battery | 1 | ~70.0 g | buy | Stores energy for flight and nights |
| Solar charger | 1 | ~8.0 g | buy | Charges the battery from the cells |
| Wiring and plugs | 1 | ~12.0 g | buy | Connects everything |
| Radio and processor | 1 | ~6.0 g | buy | Makes decisions and sends short messages |
| GPS and compass | 1 | ~3.0 g | buy | Finds position and heading |
| Camera | 1 | ~3.0 g | buy | Looks for shelter and landing spots |
| Distance sensor | 1 | ~2.0 g | buy | Measures height for landing |
| Backup locator | 1 | ~4.0 g | buy | Helps you find it if the battery dies |
| Dome shell | 1 | ~11.5 g | 3D print | Sheds rain and lets radio through |
| Belly shell | 1 | ~10.9 g | 3D print | Carries the battery and closes the bottom |
| Seal and board coating | 1 | ~5.0 g | buy | Meant to keep rain out of the dome joint |
| Screw M2 x 5 | 24 | 5.4 g | buy | Fixes the motors, legs and flight board |
| Screw M2 x 14 | 4 | 1.8 g | buy | Clamps belly, hub and dome together |
| Hinge pin | 8 | 1.1 g | buy and cut | Lets a petal turn |
| **Total** | | **about 298 g** | | |

`parts_inventory.csv` has the same list with unit weights, specs and print files. Printed part weights allow for the walls and infill listed in `README.md`, without supports. A solid hub would be about 32 g instead of 29 g.

Weight sources:

- Motor (9.34 g): https://store.tmotor.com/goods-1121-F1404.html
- Propeller (1.61 g): https://myfpvstore.com/ke73
- Flight board (4.9 g): https://rotorriot.com/collections/stacks-new/products/goku-1-2s
- Bare solar cell (about 6.5 g before cutting): https://www.pv-tech.org/editors-blog/what-the-us-navys-solar-drones-tell-us-about-thin-film-solars-potential

Exact boards, battery, charger and servos have not been chosen.

## Flight power

Hand estimates for hovering at sea level:

| Weight | 4-inch propellers | 5-inch propellers |
|---|---|---|
| 250 g | 35 W | 28 W |
| 300 g | 47 W | 37 W |
| 400 g | 72 W | 57 W |

- At 300 g, 6 Wh gives about 8 minutes on 4-inch propellers. Hot or high places cost roughly 12% more power.
- A published motor test (88.7 g of thrust for 14.8 W) is very close to this estimate: https://www.unmannedtechshop.co.uk/products/happymodel-ex1404-brushless-motor-2700kv-3500kv-for-crux35
- That test used 14.8 V. This design has a 2-cell battery (about 7.4 V), so motor winding and peak thrust still have to be checked.
- Current is about 5 A in hover and 15 A at full thrust (estimates).

## Solar and wind limits

- The cells that fit give about 8 W in full sun, not the 10 W first planned.
- With petals open, a 15 mph gust hitting them face-on pushes with about 2 N, roughly 70% of the robot's weight.
- A 2 g class servo probably cannot close a petal against that gust. It should close by about 10 mph, or use stronger servos.
- Folded petals stand up like a box around the dome and will catch wind in flight.

## Checks so far

| Check | Result | What it leaves out |
|---|---|---|
| Overlapping parts | None found | Real print tolerances |
| Petals, open to closed | Clear in 13 positions | Positions in between, and friction |
| Hard landing on one leg, 9 N (three times its weight) | Estimated pass: safety factor 2.8, target 2 | Sudden impact, falls, heat, repeated loads and screws |
| Glued and pressed fits (steps 2, 3, 8 and 16) | Unconfirmed | Needs a test print |
| Simulated hop | Took off, flew about 34 cm, landed upright, tilting less than 2 degrees | Real flight control (the simulator steadies the flight itself), strength and battery life |
| Simulated wind, parked with petals open and nothing holding it down | Stayed put at 40 km/h, slid at 50 km/h, tumbled from 60 km/h | Air forces can be off by a factor of two or more; a gust hitting the petals face-on was not tested |

The propellers hang about 21 mm above the ground. In one simulated trial, a stone near a propeller tipped the robot over at takeoff, so it needs clear, flat ground.

Not checked: crash strength, flight software, rain sealing or heat on a real build.

## Open hazards

These four are still in the design, worst first.

| Hazard | Why it matters | Suggested change |
|---|---|---|
| **No power switch** | With the battery plugged in and the shell shut, the propellers are live. Covering the cells does not stop them. | A weatherproof arming plug on top of the dome, breaking the battery's positive lead |
| **Bare propellers that can start by themselves** | They spin about 21 mm above the ground with no guards or warning, and nothing senses whether the petals are closed. | Ring guards, a position switch on each petal, and a person's radio command for every takeoff |
| **Charging when too cold or hot** | Nothing stops charging below 0 °C or above about 45 °C, which is a fire risk. A closed shell could pass 50 °C on a hot day (estimate). | A charger with a temperature sensor on the battery, and a hard-cased battery with its own protection |
| **Wiring and water** | There is no fuse, all motor current runs through a small charger of unknown rating, and rain can get in beside the legs. | A fuse near the battery, a separate motor supply, a sealed belly and a drain |

It could also fall on someone if a motor fails or the battery runs low. There is no plan yet for low battery, lost signal or a flight boundary. The suggested parts would add weight.

This review can miss things. Someone qualified should check the design before it is used.

## Assembly steps

These describe the design as it is now, with the hazards above still open. Weights are running estimates.

### 1. Lay out and weigh the parts

- Group the parts and compare each group with its expected weight.
- Frame (hub, arms, mounts, legs): 50.6 g, total 50.6 g
- Flight (motors, propellers, board): 53.2 g, total 103.7 g
- Power (battery, solar petals, charger, wiring): 147.5 g, total 251.2 g
- Senses and radio: 18.0 g, total 269.2 g
- Shell and seal: 29.3 g, total 298.5 g
- Write down the real weights. Most bought-part figures are estimates.

### 2. Glue the arm tubes into the hub

- Hub, 28.8 g: the deck that carries every other part.
- Arm tubes, 4 for 6.5 g: hold the motors out, stiffer than printed arms.
- Wear nitrile gloves with epoxy.
- Scuff the end of each tube, add epoxy to the outside, and push it fully home.
- Keep the bore clear: the motor wires run through it.
- Leave it on a flat table until cured.
- Built so far: 35.3 g

### 3. Glue the motor mounts on

- Motor mounts, 4 for 6.9 g: join each motor to its arm.
- Epoxy each on with its flat plate level with the hub deck.
- Sight across all four before the glue sets. A tilted motor wastes power.
- Built so far: 42.2 g

### 4. Screw the legs under the hub

- Legs, 4 for 7.5 g: keep the propellers off the ground.
- M2 × 5 mm screws, 4 for 0.9 g: cut their own thread in the hub.
- Feet point outward. Stop as soon as each screw is snug.
- Built so far: 50.6 g

### 5. Hang the motors under the mounts

- Motors, 4 for 37.4 g: turn the propellers, shafts pointing down.
- M2 × 5 mm screws, 16 for 3.6 g: hold the motors.
- First feed each motor's three wires through its arm tube into the hub. Extend them with thin 28 AWG wire if they won't fit.
- Never use longer screws. They can touch the windings and ruin the motor.
- Built so far: 91.5 g

### 6. Bond the solar cells to the petals

- Petal frames, 4 for 25.2 g: open to charge, fold up to fly.
- Solar cells, 4 for 21.2 g: about 8 W in full sun.
- Run a thin line of silicone along the ribs and lay the cells on.
- Press gently with a flat board. Bending cracks the cells.

### 7. Key the servo horns into the petals

- Servo horns, 4 for 0.8 g: turn the petals. They come with the servos.
- Trim each single-arm horn to fit the pocket in the petal's eye.
- Its arm must sit flush in the slot, since that carries the force. Add a drop of epoxy to stop it falling out, but none in the splines.

### 8. Pin the petals to the hub

- Hinge pins, 8 for 1.1 g: the petals turn on them.
- Set a petal's two eyes between the hub's lugs.
- Push a pin in from each side, then put a tiny drop of glue on the outer end only.
- The petal must swing freely. Ream the eyes with a 1.6 mm bit if it's stiff.
- Built so far: 139.8 g

### 9. Fit the petal servos

- Petal servos, 4 for 9.2 g: open and close the petals.
- First set each servo to its petal-open angle with a servo tester.
- Lay the petals flat. Drop the servo between its rails on the hub, then slide it until its splines seat in the horn and its case meets the stop.
- Hold the case with foam tape and a dab of silicone. Keep both off the hinge.
- Lead its cable and the petal's two cell wires to the slot in the dome's rim.
- Built so far: 149.0 g

### 10. Fix the boards to the hub

- Flight board, 4.9 g: steadies the flight and drives the motors.
- Solar charger, 8.0 g: fills and protects the battery.
- Radio and processor, 6.0 g: decides and sends messages.
- Backup locator, 4.0 g: finds it if all else fails.
- M2 × 5 mm screws, 4 for 0.9 g: hold the flight board to its posts. Use the soft washers that come with it, and point its arrow at the camera side.
- The others sit inside their corner stops, on thin foam tape.
- Built so far: 172.8 g

### 11. Tape the sensors into the belly

- Belly shell, 10.9 g: carries the battery and closes the bottom.
- Camera, 3.0 g: looks ahead, through the round window.
- Distance sensor, 2.0 g: measures height, through the bottom hole.
- The distance sensor sits inside its frame on the floor.
- Seal around both with a little clear silicone. Keep it off the lenses.

### 12. Tape the GPS inside the dome

- Dome shell, 11.5 g: sheds rain. It has no carbon in it, so radio gets through.
- GPS and compass, 3.0 g: finds position and heading.
- Stick it inside the frame at the top of the dome, square patch toward the sky and arrow forward.

### 13. Solder the cables

- Wiring, 12.0 g in all. Keep the battery unplugged, and cover the cells: they are live in light.
- Motors: three wires each, from inside the arm tubes, to the flight board.
- Cells: to the charger input. Each petal gives about 3.5 V, so group them to suit your charger.
- Battery and balance leads: through the charger, then to the board. Check first that the charger is rated for the full motor current, estimated at 15 A or more. If it is not, stop here.
- Servos, GPS, camera and sensor: follow each board's own wiring sheet.
- Leave slack at every hinge.
- Solder in fresh air.

### 14. Test it with no propellers

- Do this before you close the shell. Check for shorts with a meter first.
- Power the board through a smoke stopper.
- Check that all petals open and close together, and that the motors only run with the petals closed.
- Set each motor's direction in the flight software, as its motor map shows.
- Unplug the battery when you finish.

### 15. Put the battery in the belly

- Battery, 70.0 g: the heaviest part, about 12 Wh. Keep it unplugged.
- Power plug and cables: tuck them behind the battery.
- Set the battery between its four stops, on foam tape. Don't force a pack that is too big.
- Don't use a pack that is swollen, dented or hot.

### 16. Fit the propellers, battery unplugged

- Propellers, 4 for 6.4 g: two turn clockwise, two counterclockwise.
- The battery must be unplugged, with its plug in sight.
- Match each propeller to its motor's direction. The lettering faces up, toward the motor, so that air goes down.
- Press on, and lock with the small screws that come with the motors.
- Built so far: 277.2 g

### 17. Close the shell

- Seal, 5.0 g with board coating: keeps rain out of the joint.
- M2 × 14 mm screws, 4 for 1.8 g: clamp belly, hub and dome together.
- Brush waterproof coating on the tested boards first. Mask plugs, the barometer and the camera.
- First close it with the battery unplugged, hold it by two opposite arms, and check that it hangs level.
- This design has no power switch, so once the battery is plugged in, treat the propellers as live.
- Open the belly, plug the battery in, and close it again. Keep hands, hair and sleeves clear of all four propellers.
- Bring each cable through its slot in the dome rim, then fill the four slots with silicone.
- Built so far: 298.5 g

### 18. Weigh it and check the area

- Expected weight: 298.5 g. Real builds usually come out heavier.
- Keep hands off the propellers: the battery is now live. To make it safe to handle, open the belly and unplug it.
- Make first flights short, over soft ground, with a pilot ready on a transmitter, eye protection on and people well back.
- Check your local drone rules. In the US, 250 g or more needs registration.

## Rules

In the US, drones of 250 g or more need registration. Flying out of sight or without a pilot generally needs approval. Check your local rules before any flight.

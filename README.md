# 160 mm Drawer Pull Fit Check

_Adapted with AI assistance from the Reactor 3D Team’s original tutorial and modeling screenshots._

The hole spacing on the drawer front determines whether the pull is a replacement. The grip dimensions determine whether it will be comfortable to use. Check both before investing in a full print.

## Start with the mounting centers

Measure center to center on the drawer front. This CAD example fits a nominal 160 mm pattern. The two pockets sit at X ±80 mm in the model, and the 180 mm blank puts each center 10 mm from the outer end of the pull. If your drawer uses 96 mm holes, resize the layout around the actual centers and check the material around each pocket before reusing the other dimensions.

## Check the opening and grip separately

The U-shaped part starts as a 180 × 55 × 20 mm blank. Its opening has a 140 mm straight span and 35 mm center clearance. Compare that clearance with where fingers will reach once the back of the pull meets the drawer. The CAD example rounds the long grip edges with a 4 mm fillet. Inspect the print and deburr the contact edges before relying on the grip.

![Two inside grip edges selected for a 4 mm fillet](grip-edges.webp)

## Test one blind pocket with the actual hardware

The model uses Ø5.7 × 6 mm blind pockets for a specific M4 × 4 mm insert whose manufacturer calls for a 5.7 mm pilot. Check the pilot and minimum insertion depth for the hardware you have. Try the broad face on the bed and inspect the slicer preview around the horizontal pockets. Print a short pocket sample first and check for trapped support, fit and seating after installing the insert per its instructions.

With a 20 mm drawer front and a 1 mm washer, a 25 mm screw would nominally reach 4 mm into a flush-seated insert. The 6 mm pocket leaves a nominal 2 mm behind the insert. Measure the real stack and verify the screw engages without bottoming out. These are CAD targets and an example calculation. The source reports no physical fit or load test.

![First insert pocket diameter, depth and position](insert-pocket.webp)

## Model and original tutorial

[Download the 160 mm drawer pull STL](drawer-pull-160mm.stl) and import it in millimeters.

[Read the original drawer pull modeling tutorial](https://reactor3d.xyz/en/tutorials/3d-printed-drawer-pull) from the Reactor 3D Team.

[Reactor 3D homepage](https://reactor3d.xyz/)

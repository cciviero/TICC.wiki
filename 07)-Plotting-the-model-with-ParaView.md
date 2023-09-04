A) Open ParaView

B) Load state basic_earth_setup_v2.py (after you changed the paths) that you found in ParaViewFiles folder that is provided separately. This plots the global continental boundaries.

C) Use the filter Transform to scale with the Earth's radius: 6371, 6371, 6371

D) Open the solution you wish in sd_0.3 folder (e.g., vel_08_solx.10.dlnVp.P_eutomo.vtk)

E) Change the color scale in Mapping Data on the right side:

- choose the color palette

- set the color limit as a rectangle, not diagonal pushing the points up at the limits)

- click the second panel and rescale the max and min values of the anomalies (e.g., -0.01/0.01)

F) obtain depth slices using the filter Slice:

- Slice Type: Sphere

- Show Sphere: Center > 0, radius > 6050

- View > Animation; + botton; Slice Type - Radius; select e.g., 3482 and 6371

-Click on the Play bottons at the top to see depth slices

G) obtain cross sections using the filter Slice:

- Slice Type: Plane

- Move the arrow to select the orientation of the cross section

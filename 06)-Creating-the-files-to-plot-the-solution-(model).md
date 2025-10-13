A) in solvetomo folder edit the script plot_tomo_vtk.py to create the vtk files to plot:

- to plot the solution: put the path to the solution (inside the sd folder) and to the raymatrix files. Remember to put 'False' in column density!

- instead if you want to plot the column density: put True in column_density and the path to the column density file in the ass folder (remember to comment out the other path otherwise it will be overwritten).

B) run python plot_tomo_vtk.py

C) edit plt_Lcurve.py to create the L curve plots with the correct paths:

- path to the sd folder

- important: put the number of measurements in nrow (line 93) that you can find in the diagnostics file in the sd folder inside the inversion folder

D) run python plt_Lcurve.py

Remember:

- check lines 143 and 146: sometimes you need to add a prefix (e.g., "EU." otherwise it cannot find the tex file)

- go back to the environment (in my case ticc38)




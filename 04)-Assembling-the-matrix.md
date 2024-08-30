A) Go to the assemble_matrix folder

B) change the two paths in run_assemblematrix.py according to where you want to create the new output folder and where is the raydata_raymatrix folder created in the previous step (03).

C) make sure you have all the values of the corrections (ellipticity, crust, station elevation, Q-dispersion) as you want (e.g., hypocen_corr = [1, 20.0] where 20.0 is the shift in km)

c) run python run_assemblematrix.py

NOTE:

If you want to merge two sets of measurements you need to:

- create a new folder
- copy/move the files (i) matrixT.*, (ii) raymatrix.info.T.*, (iii) vertices.h4 and (iv) facets.h4 in the new folder
- edit the add_master_mat and assemble_dir path in run_assemblematrix.py indicating the new folder in both
- change the indent (line 60) with a new one
- run again python run_assemblematrix.py

p.s. If you have a lot of measurements and not a powerful computer, it is possible to split the process 'year by year' and then merge the matrix of all years!

NOTE (2):

If you run assemblematrix and then you kill the process, before running it again you have to change the paths in order that both are pointing to assemble matrix folder.
The use of sensitivity kernels allows us to properly distribute the sensitivity of a given seismic phase with a specific frequency content into the mantle.

A) Go into ray data_matrix folder

B) Go into pyray_data_matrix folder

C) run add_events.py (it generates the event list given the folder with measurements)

D) edit your input/input...ini file (see e.g. my input_raydata_raymatrix_P_eu_tomo2012.ini for Europe)

E) run python raydata_raymatrix.py input/input_raydata_raymatrix.ini (deactivate the environment in the local machine first otherwise the code doesn't compile > issue to resolve!)

Remember:

- you need the file bpf.omega_m inside your folder with measurements. This file contains the filters to get the kernels);

- you need the initial grid (to start with a coarse spacing) in the form of files vertices.h4 and facets.h4 to put inside src_raydata_raymatrix/files ( in the example the grid is 400 km).

- the indent has a limited number of characters (not to long!)


P.S. If you decide to add the P-diffracted phases, you should change some paths and details in the (i) script add_events.py:

- path to the P-diffracted folder;
- fmt_dir with the format compatible with the events in the pdiff folder

and in the (ii) input file for raydata_raymatrix.py:

- phase = Pdiff;
- min_epi = 95; max_epi = 180;
- req_bands up to band05;
- and all the related paths.

Then, we should add the output in the assemble matrix folder as done with the other additional data included.

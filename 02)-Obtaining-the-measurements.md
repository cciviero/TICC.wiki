A) Go into the ffprocessing folder

B) Add a list of events that we want to process in the selected_events.txt file OR define year in lines 138-139 of the input file and keep False in line 142 selected_events.

C) Edit the file input_file.in in the inputs folder (see e.g. the file input_ffprocessing_P.ini for tomography Europe). 
NB: if you want to process just some selected events put 'selected_events = True'; if you want to process an entire year put the flag 'selected_events = False' and add the chosen year in line 139, flag 'evproc_max_year'.

D) run _either_ python ffprocessing.py inputs/input_file.ini _or_ mpiexec -np 4 python ffprocessing.py inputs/input_file.ini (job in parallel)

E) if you want plot the time shift and cc histograms edit script plot_ffproc_output.py adding the path to the measurements (input path) and the path to the data (original path). It will create a folder stat_plots* inside the the folder with measurements.

Remember: 

- We need to download the source time functions dataset from the http://scardec.projects.sismo.ipgp.fr before running the processing code.

- We need to download the 1D Syngine Earth reference model from http://ds.iris.edu/ds/products/syngine/. Command to download it from terminal:
mkdir IASP91_2s
cd IASP91_2s
mkdir PX PZ PX/Data PZ/Data
wget -O PZ/Data/ordered_output.nc4 "http://ds.iris.edu/files/syngine/axisem/models/iasp91_2s/PZ/Data/ordered_output.nc4"
(In my case, it doesn't work!)


Shorter is the period more precise id the calculation but slower the computation. 1D model suggested: IASP91_2s (folder given by Maria for now). To test the code, I suggest to use PREM_20s, which is much quicker.

- After downloading, some waveforms recorded by stations outside the region of interested could be included in the dataset (some servers ignore the rectangle region given). In order to avoid processing these data, remember to add the coordinates of the region in line 76 (real_rect) in the input file.

- To edit line 32 of the input changing the name of the file
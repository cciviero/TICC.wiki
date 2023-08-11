A) Go in the ffprocessing folder

B) Add a list of events that we want to process in the selected_events.txt file

B) Edit the file input_file.in in the inputs folder

C) run python ffprocessing.py inputs/input_file.ini

Remember: 

- We need to download the source time functions dataset from the http://scardec.projects.sismo.ipgp.fr before running the processing code.

- We need to download the 1D Syngine Earth reference model from http://ds.iris.edu/ds/products/syngine/. Shorter is the period more precise id the calculation but slower the computation. 1D model suggested: IASP91_2s (folder given by Maria, not in the SAGE website). To test the code, I suggest to use PREM_20s, which is much quicker.
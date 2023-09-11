A) Go to solvetomo folder

B) edit the script run_solvetomo.py changing again the two paths for the input folder (from assembling matrix step) and output folder.

C) decide the number of iterations

D) run python run_solvetomo.py

E) check the best values for Xi and decide which solution to plot


Remember:

- deactivate conda env ticc38 in the local machine to run the inversion ( in my case it doesn't work with the fortran version I have in ticc38!). To run the script with openMPI in the virtual machine deactivate the env and install the openmpi compiler (for Ubuntu machine I used apt-get install libopenmpi-dev and it worked).

- indent (line 78) must be the same as what defines in assemble_matrix

- make sure you have the correct mpi in lines 34-35 (you can choose between mpif90.openmpi/mpirun.openmpi or mpifort/mpiexec)

- for ISC data, put number of cores more than 2!
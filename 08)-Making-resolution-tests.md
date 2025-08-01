1) Make a new folder res_test and include the in_res file where you design the test, see the example below of the input file:

vertices.EUv1
P_181124_EUv1
2
200
3
-50 60    8
20   80      8
3000 6300  600
res_181124
1
0.6
res_181124 

N.B. The indent in line 2 is the indent of the inversion, the two indent in lines 9 and 12 are the new indent for the testing!

2) Go to the folder resolution_test

3) Change the paths in the script run_resolution_test.py paying attention to:
- line 26: path to the assemblematrix folder of the inversion
- line 28: path to the solver of the inversion
- line 37: the indent used during the inversion (same as line 2 in the input file)
- line 39: the new indent for the resolution test (same as lines 9 and 12 in input file)
- line 43: the input file

4) Run python resolution_test.py (to generate the input structures and compute theoretical travel-times)

5) Go to the folder solvetomo

6) Edit the script run_solvetomo.py using:

- same in_path and out_path: the folder where the resolution test has been designed
- line 78: indent of the inversion (output of the in. file, line 9 and 12)

7) run python run_solvetomo.py (env: ticc38)
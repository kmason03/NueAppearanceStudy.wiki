This page contains a description of my oscillation studies in the whipping star repository, in the [Appearance](https://github.com/kmason03/whipping_star/tree/kmason_3plus1/Appearence) folder. They are designed to be run on the Tufts cluster. 

NOTE: Many of the scripts used here were made before Taritree's update. They still run, just not as quickly. Also may use out of date minimizer.

## **Tutorial**

Goal of Tutorial: run a toy Feldman-cousins' method and get a toy sensititivty. 

Simple description: 
* general inputs: an energy spectrum histogram for both 1e1p and 1mu1p selections. A combined covariance matrix which contains our systematic uncertainties and shows how energy bins vary together.
* We are going to run with the joint 1e1p + 1mu1p selections and inputs. The bins of the energy spectrum are the same as the main analysis, as well as the covariance matrices. We are performing fits with three oscillation parameters: delta m^2_{41} [eV^2], Ue4, and Umu4. We will look over a 3D grid of parameters from [0.01,100], [0.01,0.5], and [0.01,0.5] respectively. Our grid will test 5 values in these ranges on a log scale (5x5x5 or 125 parameter sets). 
* We want to determine a sensitivity. This means we will pretend our observed data is exactly equal to the null oscillation model. We want to figure out two things. What are the best fit oscillation parameters? What is the agreement with the other parameter sets?
* To accomplish this I use a -2 log likelihood function (-2LLH). The parameters which give the lowest -2LLH are the best fit. This is where the minimizer algorithm comes in. Instead of testing only the grid points, this searches the parameter space with finer resolution. -2LLH = ln(det(M_sys)) + (sum over i,j) (N_obs_i-N_exp_i) x M_ij x (N_obs_j-N_exp_j)
* Next we want to compare the -2LLH at each grid point to the best fit value to see if they are also in agreement. This is what I call R (for ratio). R = -2LLH at grid point - -2LLH at best fit.
* Now we have an R value at every point in parameter space, but how do we interpret them? This is where we use the Feldman Cousins' method. At each grid point throw N fake universes. The possible fake universes are determined by the oscillation parameter and our covariance matrix. For each fake universe, we calculate an R value at the point the universe was thrown from, again using the minimizer to determine best fit. After this is done, in a python notebook I bring all of this together. At each grid point we want to determine a 90% confidence R_crit. This is the value which 90% of universes thrown from that point are less than.
* Note: this FC step is the one that is particulary computing heavy and takes a long time to run.
* Finally we compare this R_crit map to our map of R from the sensitivity. If R_sens<R_crit, the oscillation parameters will be allowed if data=null model.

Steps:
* The script to run this is in whipping_star and the notebook to make plots is in this repository.
* First set up the whipping_star repository on Tufts with [these instructions](https://github.com/kmason03/whipping_star/wiki/Running-on-the-Tufts-cluster)
* Edit the xml to point to your version of the files (if you wish, everyone should have access to the default path). This is also where you can change things like POT scaling, energy spectrum binning, and final selection cuts.
* Run the toy script (takes ~25 minutes) 
```
cd <whipping_star dir>/build/Appearence/
make
./DL3plus1_FCtutorial
```
The output is three text files. One has the -2LLH for the sensitivity at each grid point (sensitivity_tutorial.txt). Each line is its own grid point. The next has the has the FC results (FC_tutorial.txt). There is one line for each universe for each grid point. The line has the R value, the -2LLH bf, -2LLH pt, and the best fit oscillation parameters in the order of delta m^2, Ue4, and Umu4. Finally the last text file contains the grid point edges (bins_tutorial.txt).

* Now we have to run the jupyter notebook to get the plots. Copy the output text files to where ever you have this NueAppearenceStudy repo set up. (i.e. `scp *txt kmason@lnstrex.mit.edu:/home/kmason/fullosc/NueAppearenceStudy/.`)

* My instructions on the trex machine: (replace 800X with an open node, I use 8004)
```
ssh  -L 127.0.0.1:800X:localhost:800X <username>@lnstrex.mit.edu
source /usr/local/root/6.16.00_py3/bin/thisroot.sh
jupyter notebook --port=800X
```

## **Description of Studies**
All scripts in [whipping_star/Appearence](https://github.com/kmason03/whipping_star/tree/kmason_3plus1/Appearence). Some of these scripts are out of date now, but left for reference as they were used for some of my thesis plots.

Instructions for running (starting in whipping_star dir and assuming you have already set up):
```
cd build/Appearence/
make
./<scriptname> <any necessary inputs>
```

List of scripts:
* DL3plus1_data.cc: Data Results (thesis version)
* DL3plus1_fakedata.cc: Fake data studies (Wilk's theorem)
* DL3plus1_FC.cc: (out of date) original FC tests used for thesis. Kept in case any checks are needed
* DL3plus1_FCTests.cc: (out of date) Taritree's FC tests 
* DL3plus1_FCtutorial.cc: tutorial script described above
* DL3plus1_FCwregen.cc: Katie's final FC script!! used to run full grid jobs.
* DL3plus1_massgen.cc: (no longer necessary, be be helpful for quick tests) Pre-generate oscillation spectra for different Delta m^2
* DL3plus1_siginject.cc: signal injection study
* DL3plus1_sysgen.cc: USED ON FERMILAB ONLY. generates reweightable systematic uncertainty
* DL3plus1_testregen.cc: (out of date) Taritree's regen tests
* DL3plus1Sens.cc: gets the sensitivity -2LLH at each grid point
* DL3plus1AppearenceSens.cc: (very out of date) original 2d only nue appearence. may be useful for cross-checks?


## **Setting up and running grid jobs**
Location: `whipping_star/gridscripts/`, [github link](https://github.com/kmason03/whipping_star/tree/kmason_3plus1/gridscripts)

Many of the studies are set up to have corresponding grid scripts. The most important right now is DL3plus1_FCwregen.cc, but you can see other examples in the directory.

DL3plus1_FCwregen is set up  currently to run 1000 psuedo-experiments for a specified grid point. Running the script 15625 times is a job for the cluster! The maximum number you are allowed to submit at once is 2000. I often submit 1995 so I have a few slots for interactive nodes. There are a few things you need to do/change to run this yourself. Also, make sure you are testing every step of the way. First in an interactive node with just a few universes, then a single grid job, then check output of single job. This process in particular is computationally heavy

1. Make sure you have built any changes you made to the main script. (i.e. if you change paths/ num for fake universes/ etc.). This is done on an interactive node (instructions [here](https://github.com/kmason03/whipping_star/wiki/Running-on-the-Tufts-cluster) ). 

2. Now go back to the login node and navigate to the grid scripts directory. There are two scripts: runjob_FCFull.sh and submit_runjob_FCFull.sh. The submit script specifies the grid job setting and launches the container for each job. 

3. Setup the input list of files. The script `getmakeups.sh` makes a list of all the expected output files. Change the path and file name in the third line to be what you want. Then run: 
```
source getmakeups.sh
```

4. For the first time running, copy the list of all files to be the makeup files list. This is what the grid jobs will run over.
```
scp allfiles.txt makeuplist.txt
```
5. Edit the submit_runjob_FCFull.sh script. These are the lines that are the submission parameters.
* job names `#SBATCH --job-name=FCmakeuptest`
* log names: `#SBATCH --output=log-FCmakeup`
* where to run. wongjiradlab also works if it isn't being used. `#SBATCH --partition batch`
* maximum time for a single job. I was super generous to allow for complicated minimizations. You can get away with 20 hours, then increase it for final makeup jobs  `#SBATCH --time=0-60:00:00`
* how much memory: I found 4000 for the first batch was sufficient, then increased it for the second round of makeups `#SBATCH --mem-per-cpu=6000`
* how many jobs to run: max =1999: `#SBATCH --array=0-1230`
* some of the nodes do not load the container properly. exclude them: `#SBATCH --exclude=i2cmp001,i2cmp023,c1cmp003,c1cmp004`

Also edit the directory paths to your version

6. Edit `runjob_FCFull.sh`. change the following lines to point to the list of makeup files you want to run and to the grid point id in that list.
```
makeupfile=`sed -n ${line}p <work_dir>/whipping_star/gridscripts/makeuplist.txt`
jobnum=${makeupfile:104:5}
```
Also make sure the output files are moved to a directory you want them in.

7. Submit the batch of jobs.
```
sbatch submit_runjob_FCFull.sh
```
You can monitor the progress with 
```
watch squeue -u <tufts username>
```

8. Once they finish, check the length of the output files (you will have to edit the path this script), make a list of completed jobs, update the list of jobs to run, then resubmit.
```
source checklength.sh
ls <full path to outputs>/*  > successful.txt
diff --new-line-format="" --unchanged-line-format=""  allfiles.txt successful.txt >makeuplist.txt
sbatch submit_runjob_FCFull.sh
```

9. Once everything has finished (~1 week of submitting a batch everyday), copy everything over to where you run notebooks. I use `FCMethod.ipynb` to analyze my results. You can do this partway through to check outputs as well.
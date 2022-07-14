Broadly speaking the steps for the 1m1p NuMu Disappearance Search are similar to the 1e1p+1m1p Nue Appearance Search. Here are some details to help outline the project:

This uses a separate branch of Katie's fork of whipping_star:
https://github.com/kmason03/whipping_star/tree/kmason_3plus1

Note that before you start working with this, you'll need to have Formed Input Root Files as described here:
https://github.com/kmason03/NueAppearanceStudy/wiki/Form-Input-Root-Files, you'll want to run form_input_to_sbnfit_forJosh#.cpp where # goes from 1-3 to do each run, but otherwise the process is the same as Katie's tutorial.

I've got a branch in Katie's forked repository: 
https://github.com/kmason03/whipping_star/tree/jmills_3plus1
but also my repository exists on the Tufts Cluster here:
`/cluster/tufts/wongjiradlabnu/jmills09/thesis_whipping_star/whipping_star/` If you are looking for any files, and they seem to be hardcoded to `/cluster/tufts/wongjiradlab/jmills09/whipping_star/` then they SHOULD have been moved to the above directory, but search the old cluster's folders 

The analysis scripts live in NuMuDisappearance/, and make use of functions I wrote in MillsFunctions.h and .cxx in inc/ and src/ respectively.

To start, first you need to run `source start_container.sh` and then `source thatroot.sh`. This gives you access to SBNfit (in the container) and ROOT. Edit the thatroot.sh script to have the line pointing to your working directory, not mine. This will give you a handle command `makewhip` which will build the repository for you. But if you don't want to use that, then to build run:
`cd build/` (make a build directory if needed for first time),
`cmake ../`,
`make`

This should put several executable scripts in `build/NuMuDisappearance/`

Here are some brief overviews:

First and foremost:
`DLNuMuDisappearance_MassGen.cc` -- This script generates the oscillation spectra assuming a dM so that we can save that spectra and scale it by the appropriate sin22 theta term. Run this once first to make and save a bunch of root files that will get loaded by the other scripts.

`DLNuMuDisappearanceSens_BaseChi2.cc` -- This script creates the sensitivity mapping of R (neg log likelihood) values by assuming the null CV spectrum is our observation, and comparing to the grid point's oscillated expectation (and the best fit). Outputs 625 (25x25 grid points) values to `rterms_1x_nonfreq.txt`

`DLNuMuDisappearanceSens_OneBinSaveTest.cc` -- This script is responsible for calculating the R values for different universe throws across our grid. It will calculate the distribution of R values for a grid point so that we can calculate R-critical at 90% confidence. It should be run via `./DLNuMuDisappearenceSens_OneBinSaveTest --mi #` where # is the delta-mass index from 0-24. The script will then calculate the R values for each grid point on the specific mass row of our grid. Tufts Cluster Scripts in gridscripts/ `submit_UniThrow.sh` and `UniThrowjob.sh` give examples on how to submit a batch of 25 jobs to do all the grid points. 

`DLNuMuDisappearanceSens_DataTest.cc` -- This script creates the grid of R values using the Data. The data bin values are hardcoded in rather than reading from a file. Make sure that the fakeData (its a bad name, I know) vector is set to the data values.

Scripts `_RateOnly.cc` and `_ScalingTest.cc` are to perform a single bin, rate-only analysis, and a scalingtest (pretend we have higher stats) analysis. 

Once you've ran a script and have the R-term output files you need, you can jump over to a separate repository 
https://github.com/kmason03/NueAppearanceStudy/tree/jmills_branch Note the jmills_branch. My instance of this repository exists on TREX, in `/home/jmills/workdir/Disappearance/NueAppearanceStudy/` In `/home/jmills/workdir/Disappearance/` there is an `infiles/` directory with input files, and a `newLimits/` directory that I keep the saved disappearance sensitivity and exclusion contours. Here you'll find jupyter notebooks that are conveniently set up to plot your results. There are two main notebooks, first you want to use `FrequentistStudyPlots-ShapeRate.ipynb` to analyze the RTerm outputs, and save contours. You'll note things get saved in the newLimits directory mentioned. These limit contours are then plotted using the SensContourOverlay.ipynb notebook.

I've tried to be sure to copy all files you need for this repository into `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/SBNfitoutputs_1m1p` on the cluster, mirroring Katie's tutorial.

Also note a few other scripts:
`NormUncertainty.py` -- This script makes plots of the normalization uncertainty from the different systematics



         _==/            i     i           \==_ 
        /XX/             |\___/|            \XX\    
       /XXXX\            |XXXXX|            /XXXX\   
      |XXXXXX\_         _XXXXXXX_         _/XXXXXX|   
     XXXXXXXXXXXxxxxxxxXXXXXXXXXXXxxxxxxxXXXXXXXXXXX   
    |XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX|  
    XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX   
    |XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX|   
     XXXXXX/^^^^^\XXXXXXXXXXXXXXXXXXXXX/^^^^^\XXXXXX    
      |XXX|       \XXX/^^\XXXXX/^^\XXX/       |XXX|    
       \XX\        \X/    \XXX/    \X/       /XX/    
           \        |      \X/      |       /     

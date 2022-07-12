dlana files saved on the Tufts Cluster: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/`

Selection are here: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/selection_txtfiles/1mu1p` 

Pi0Weight Files: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/pi0weights_txtfiles/1m1p`

Covariance Matrices: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/covmat_detsys_1m1p` and `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/covmat_rwtable_1m1p`

The code repository to run the selection starting on the dlana files is kept in 
[https://github.com/nickkamp1/1e1pSelectionPrime/tree/1m1pEnsemble](https://github.com/nickkamp1/1e1pSelectionPrime/tree/1m1pEnsemble)

This is a private repository of Nick Kamp's nwkamp@mit.edu that you will need to get permission to clone. If that's a problem, then I've (Joshua Mills) cloned a fresh untouched version and put it on the Tufts Cluster in `/cluster/tufts/wongjiradlabnu/jmills09/1e1pSelection/` you might need Taritree's help to get permission to copy it out of there, but that should help. 

If cloning from github, you want the **1m1pEnsemble** branch (not main!). I've included some helpful commands on copying the appropriate files for this to run in the file `NotesToGetRunning.sh` in the repo's base directory. Now when this code was originally run it was done in jupyter notebooks, but I've since changed the code to run simple python scripts for an easier time keeping things straight. There are 4 basic scripts to worry about, and they all sit in the BDT folder. Specifically (in order they should be run) they are:

1. BDT/Script_TrainBDT.py
2. BDT/Script_FinalPred_MC.py
3. BDT/Script_FinalPred_Data.py
4. BDT/Script_PlotMaker.py

These scripts are modeled after the notebooks: BDT/TrainBDT_py2.ipynb, BDT/FinalPredictionBDTensemble_jmills_2.ipynb, BDT/FinalPredictionBDTensemble_DATA.ipynb and BDT/StackedPlotMaker-NewFilterCheck.ipynb

The first script is responsible for loading in the dlana files and training BDTs to separate well reconstructed CCQE 1m1p events from background. It is quite slow, and seems to take O(6-12 hours) to train a 10 BDT ensemble for each run. The BDT weights are saved in BDT/BDTWeights/new/ScriptDirDefault The second and third script take those BDT ensembles and apply them to the Prediction ( _MC.py ) and the Observation ( _Data.py ). The BDT ensemble is applied differently because Prediction events are only scored using their validation BDTs in the ensemble. Further the data files do not have all the truth variables. Once scored, these scripts dump the output in the form of Parquet files. The MC script is somewhat slow, but the Data script is very fast.

Script 4 is responsible for making Plots of the format the DL group has made in the past for our different variables. It imports covariance matrices and pi0weights and has the POTs of samples hardcoded in. The script runs pretty fast. By default it only plots the reco energy spectrum, but lines can be uncommented to plot and save other variables. Plots are placed in BDT/Plots/TAGNAME/

These scripts make use of functions/classes kept in 
* BDT/BDTHelper.py
* BDT/PlottingScripts.py
* BDT/SelectionDefs.py
* BDT/SelectionHelper.py

If for some reason you cannot find a file you need, I have (at time of this writing) a working repository on Taritree's Mayer Computer, in directory:
`/home/jmills/workdir/trial_1m1pSel/1e1pSelectionPrime/`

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

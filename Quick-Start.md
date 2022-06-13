# 3 + 1 sterile neutrino oscillation study using joint 1e1p and 1mu1p selections 

Welcome to the NueAppearenceStudy wiki!

My thesis (on MicroBooNE docdb, you can email me for it if you don't have access): <add link> 

For questions contact: masonkatie31@gmail.com

Full analysis requires: Access to tufts cluster (if grid resources are needed, else can just use fermigrid), access to fermigrid, access to place to run notebooks (I use lnstrex machine, can also use personal computer).

![Flow chart of the code steps](https://github.com/kmason03/NueAppearenceStudy/blob/main/CodeFlowChart.png)


NOTE: the work shown here also requires the [whipping_star](https://github.com/kmason03/whipping_star/tree/kmason_3plus1) repository. 

To run the notebooks in this repository I use the lnstrex.mit.edu machine. Many of the lab computers have the packages already installed. One could also use their personal computer. These also have varying degrees of importance depending on which plots you are trying to make. ROOT and matplotlib are critical

Needed packages (continuing to update as I go through everything):
* matplotlib
* pickle
* pandas
* numpy
* math 
* scipy
* textwrap
* seaborn
* mpl_toolkits
* ROOT
* sklearn
* xgboost
* scikit-learn (two different versions: 0.19.0 for 1e1p selection BDT, 0.24.2 for everything else)


## **Setup all the inputs**

Step 1: Run dlana through the production team (gen 1). For existing file sets, check the [AnalysisTools](https://microboone-exp.fnal.gov/at_work/AnalysisTools/) page. Requires fermilab account.

Description: dlana files are the outputs of the deep-learning reconstruction chain. They are root files containing the reconstructed info used in our selection (and truth info if they are simulation). A subset are fvv files which only has the information that is needed directly for the selection.

Step 2: Transfer files to tufts instructions (from 2021, may not be completely up to date): [Full-Transfer-Process](https://github.com/LArbys/singularity-xrootd/wiki/Full-Transfer-Process). Google doc with location of already transfered files on Tufts: [File locations](https://docs.google.com/spreadsheets/d/10hCG7TKdz8cop-NViq_OMFXHRIPNJeFbh2cfBakcvTs/edit#gid=0)

Step 3: [Run 1e1p BDT selection and make txt files](https://github.com/kmason03/NueAppearenceStudy/wiki/1e1p-Selection) (to do: get the 1mu1p selection instructions from Josh)

Description: takes the dlana root files and runs the 1e1p BDT on them. Outputs needed for this study are txt files where each line is a list of many reconstructed variables for each event. This was originally designed for the LEE so many variables are not actually used, but they are kept here in case cross checks are needed.

* Input files: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/dlanainputs`
* Output files: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/selection_txtfiles`

Step 4: [Get the pi0 weight text files](https://github.com/kmason03/NueAppearenceStudy/wiki/Getting-the-pi0-weights)

Description: We apply event weights to all our selections based on the pi0. If there is a true neutral pion in the event it is given a weight. If there is no pi0, the weight given is 1.0. The output is another set of txt files. It lines up with the selection files and gives the additional event weight.

* Input files: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/selection_txtfiles` , `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/pi0truth_jsons`
* Output files: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/pi0weights_txtfiles`

Step 5: [Form SBNFit input root files](https://github.com/kmason03/NueAppearenceStudy/wiki/Form-Input-Root-Files)

* Input files: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/selection_txtfiles` , `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/pi0weights_txtfiles`
* Output files: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/selection_rootfiles`

Step 6: Get [Detector Systematics](https://github.com/kmason03/NueAppearanceStudy/wiki/Detector-Systematic-Uncertainties) 
* Input files: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/detvar/inputs/`
* Output files: (combined) `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/detvar/outputs/covMat_Enu_Tot_bigbin.csv`, (1e1p only) `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/detvar/outputs/`

Step 7: Get [Reweightable systematics](https://github.com/kmason03/NueAppearanceStudy/wiki/Reweightable-Systematic-Uncertainties) and combine

* Input files: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/selection_rootfiles`
* Output files: (reweightable only)  `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/aux/DL_full.SBNcovar_bigbin.root`, (combined) `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/aux/katieversion_bigbins_tot.SBNcovar.root`

## **Run all of the SBNFit studies**

Studies include: Wilks' theorem sensitivity, Fake data studies, Data results, FC Results (in progress)

SBNfit is contained in [whipping_star](https://github.com/kmason03/whipping_star/tree/kmason_3plus1)

A description of the scripts I use can be found in [SBNfit Oscillation Studies](https://github.com/kmason03/NueAppearanceStudy/wiki/SBNfit-Oscillation-Studies). Also included is a tutorial script to learn how the code works.

## **Analyze Results and Make plots**

Note: my versions of these plots are saved as pickle files. If only formatting changes are needed you can quickly load them into python and make changes. They are: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/plotpkls`

My inputs to these notebooks are all saved: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/SBNfitoutputs`. They are my outputs from the previous steps

Step 1: Setup this repository. I use one of the lab computers

Step 2: Transfer any output text files from Tufts or whereever SBNFit was run to this directory.
do in this repository 

Step 3: Launch jupyter notebook. 

Step 4: Edit notebooks as needed and run. Some file paths are hard coded as well as plot formatting. A description of the notebooks can be found in [Final Analysis Notebooks](https://github.com/kmason03/NueAppearanceStudy/wiki/Final-Analysis-Notebooks)
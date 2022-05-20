# 3 + 1 sterile neutrino oscillation study using joint 1e1p and 1mu1p selections 

Welcome to the NueAppearenceStudy wiki!

For questions contact: masonkatie31@gmail.com

Full analysis requires: Access to tufts cluster (if grid resources are needed, else can just use fermigrid), access to fermigrid, access to place to run notebooks (I use lnstrex machine, can also use personal computer).

![Flow chart of the code steps](https://github.com/kmason03/NueAppearenceStudy/blob/main/CodeFlowChart.png)


## **Setup all the inputs**

Step 1: Run dlana through the production team (gen 1). For existing file sets, check the [AnalysisTools](https://microboone-exp.fnal.gov/at_work/AnalysisTools/) page. Requires fermilab account.

Step 2: Transfer files to tufts instructions (from 2021, may not be completely up to date): [Full-Transfer-Process](https://github.com/LArbys/singularity-xrootd/wiki/Full-Transfer-Process). Google doc with location of already transfered files on Tufts: [File locations](https://docs.google.com/spreadsheets/d/10hCG7TKdz8cop-NViq_OMFXHRIPNJeFbh2cfBakcvTs/edit#gid=0)

Step 3: [Run 1e1p BDT selection and make txt files](https://github.com/kmason03/NueAppearenceStudy/wiki/1e1p-Selection) (to do: get the 1mu1p selection instructions from Josh)

Step 4: [Get the pi0 weight text files](https://github.com/kmason03/NueAppearenceStudy/wiki/Getting-the-pi0-weights)

Step 5: [Form SBNFit input root files](https://github.com/kmason03/NueAppearenceStudy/wiki/Form-Input-Root-Files)

Step 6: get reweightable systematic uncertainties

Step 7: get detector systematics

Step 8: put all inputs on tufts to run SBNFit code

## **Run all of the SBNFit studies**

Studies include: Wilks' theorem sensitivity, Fake data studies, Data results, FC Results (in progress)

SBNfit is contained in [whipping_star](https://github.com/kmason03/whipping_star/tree/kmason_3plus1)

## **Analyze Results and Make plots**

Step 1: Transfer any output text files from Tufts or whereever SBNFit was run to this directory.
do in this repository - add in all the instructions on how I run notebooks
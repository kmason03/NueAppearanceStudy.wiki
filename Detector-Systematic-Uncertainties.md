Detector Systematics are based on code by Ran + Davio. We need to get it seperately for each selection. **Need Ran to fill out how to combine them and Josh to get the 1m1p version**


Input parquets: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/detvar/inputs/`

Output folder (text files of the format Ran needs and covariance matrices for use on their own): `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/detvar/outputs/`

To save space I did not copy all the input dlanafiles to my directory. The location on Tufts of each file can be found in this [spread sheet](https://docs.google.com/spreadsheets/d/10hCG7TKdz8cop-NViq_OMFXHRIPNJeFbh2cfBakcvTs/edit#gid=0).

A presentation about the KDE smoothing we utilize can be found [here](https://microboone-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=35062) (need access to the docdb to view)


# Detector Systematics
Step 1 (if using new samples): make parquets from dlana files using [PickleSamples-FinalFiles-1e1p.ipynb](https://github.com/kmason03/NueAppearanceStudy/blob/main/DetVar/PickleSamples-FinalFiles-1e1p.ipynb)

Step 2: Run the notebook to get the 1e1p covar and text files. Paths to inputs, binning, and selection are hard coded. The binning used is the one for my 3+1 study. Notebook: [DetSys-1e1p.ipynb](https://github.com/kmason03/NueAppearanceStudy/blob/main/DetVar/DetSys-1e1p.ipynb)

Step 3: Send text files to Ran to get the combined version csv files. (This needs to be replaced with Ran's code)

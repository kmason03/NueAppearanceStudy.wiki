This section contains the instructions for running the 1e1p selection and creating text files. All  of this step is performed using this repository. These instructions use Nick's 1e1p BDT ensemble. If you are replacing with a new selection, you just want to make sure you format the outputs the same way so they can easily be used for other steps.

Before running this section you need to mess with the version of scikit-learn. Install the version needed for BDT: `pip install -U "scikit-learn==0.19.0"`

For reference, Nick Kamp's 1e1p Repository:
https://github.com/nickkamp1/1e1pSelectionPrime

# Turn dlana files into text files/pickles

First grab the input dlana files needed. All of the gen1 input files are stored on tufts (`/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/dlanainputs`). Transfer them to whereever you run the notebooks. Some are also stored in the cloud storage [here](https://tuftscloud.sharepoint.com/sites/WongjiradLab-01/Shared%20Documents/Forms/AllItems.aspx?viewid=0033ee73%2D3873%2D4f33%2Daa7e%2Da1f5ab5b1460). These files and their details are listed in: [Book Keeping Info](https://github.com/kmason03/NueAppearenceStudy/wiki/Book-Keeping-Info) 

The notebook to run the selection in [httpNueAppearanceStudy/FilePrep/FinalPredictionBDTensemble.ipynb](https://github.com/kmason03/NueAppearanceStudy/blob/main/FilePrep/FinalPredictionBDTensemble.ipynb). Check all the file paths as these are hardcoded. Also, this process is memory intensive for a notebook. This version of the notebook is set up to run all samples, but in practice this will crash. I comment out whichever files I don't need to run.


My output text files from this step are saved on the tufts cluster here: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/selection_txtfiles/1e1p`

Along the way, this notebook also saves parquets of the selections. I don't use them, but they may be useful if you want to quickly make plots/checks of the selection. 


When you finish, make sure to put the right version of scikit-learn `pip install -U "scikit-learn==0.24.2"`


This section contains the instructions for running the 1e1p selection and creating text files. All performed using this repository.

Before running this section you need to mess with the version of scikit-learn. Install the version needed for BDT: `pip install -U "scikit-learn==0.19.0"`

# Turn dlana files into text files/pickles

First grab the input dlana files needed. All of the gen1 input files are stored on tufts (`/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/dlanainputs`). Transfer them to whereever you run the notebooks. Some are also stored in the cloud storage [here](https://tuftscloud.sharepoint.com/sites/WongjiradLab-01/Shared%20Documents/Forms/AllItems.aspx?viewid=0033ee73%2D3873%2D4f33%2Daa7e%2Da1f5ab5b1460). These files and their details are listed in: [Book Keeping Info](https://github.com/kmason03/NueAppearenceStudy/wiki/Book-Keeping-Info) 

The notebook to run the selection in NueAppearenceStudy/FilePrep/FinalPredictionBDTensemble.ipynb


My output text files from this step are saved on the tufts cluster here: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/selection_txtfiles/1e1p`


When you finish, make sure to put the right version of scikit-learn `pip install -U "scikit-learn==0.24.2"`
# Other useful scripts


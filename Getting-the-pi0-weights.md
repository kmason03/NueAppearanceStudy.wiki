Input files needed: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/selection_txtfiles/` (contains both 1e1p and 1mu1p selections in subdirectories), `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/pi0truth_jsons/` (contain pi0 true momentum. Gen2 should save this info with the rest of the truth variables if it is needed)

Output files: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/pi0weights_txtfiles`

## Get JSON Files with Truth Info on Tufts

todo: describe how jsons are made with dlleeunified 
 
## Apply Weights to Selections

This step is all done in a notebook in this repository and should be straight forward
1. Go to FilePrep/Pi0BackgroundWeights_1e1p.ipynb
2. Alter input text files from selections and input truth json files if necessary. The paths are all hardcoded currently to my version.
3. Run the notebook. Output is a text file of each selection with the events and the weights. A weight of 1.0 is given for events with no true pi0.
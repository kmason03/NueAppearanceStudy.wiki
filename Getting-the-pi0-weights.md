## get files with truth info on tufts

todo: describe how jsons are made with dlleeunified 
 
## Apply weights to selections

This step is all done in a notebook in this repository and should be straight forward
1. Go to FilePrep/Pi0BackgroundWeights_1e1p.ipynb
2. Alter input text files from selections and input truth json files if necessary.
3. Run the notebook. Output is a text file of each selection with the events and the weights. A weight of 1.0 is given for events with no true pi0.
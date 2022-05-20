This step takes the selection txt files and the pi0 weight files and combines them into the root files need for SBNFit.

This step is done using my branch of whipping star, originally based on Lauren's code. In order for this code to run in its current form, you need to be on the fermilab grid.

[My Whipping_Star branch](https://github.com/kmason03/whipping_star/tree/kmason_3plus1) 

[Setup on Fermilab Cluster](https://github.com/kmason03/whipping_star/wiki/Running-on-Fermilab-Cluster)

# Instructions for running this code

1. Gather all the required text files and pi0 weight files. Mine are saved on the Tufts cluster **ADD PATH TO DIR**. Move all of them to: `<workdir on fermilab>/whipping_star/FormInputs/.`

2. If running as is:
```
# first do setup, then 
cd <workdir on fermilab>/whipping_star/FormInputs/.
make
./form_input_to_sbnfit_run1
./form_input_to_sbnfit_run2
./form_input_to_sbnfit_run3
```
This takes a while (~ few hours) you probably want to run in a screen.

3. If you need to edit anything: (note that there are a few examples)
* Katie's 1e1p osc files: form_input_to_sbnfit_forAppearence_run*.cpp
* Nick's 1e1p (from Lauren): form_input_to_sbnfit_forNick.cpp
* Josh's 1mu1p (from Lauren): form_input_to_sbnfit_forJosh.cpp
* Katie's pi0 version: form_input_to_sbnfit_forKatie.cpp

Things to change for a new version:
* Hardcoded paths to point to the right text files.
* Make sure all indices being read in match to the correct variables in the text files.

This page contains a description of my oscillation studies in the whipping star repository, in the [Appearance](https://github.com/kmason03/whipping_star/tree/kmason_3plus1/Appearence) folder. They are designed to be run on the Tufts cluster. 

NOTE: Many of the scripts used here were made before Taritree's update. I am working on updating them.

**Tutorial**

Goal of Tutorial: run a toy Feldman-cousins' method and get a toy sensititivty. 

Simple description: 
* We are going to run with the joint 1e1p + 1mu1p selections and inputs. The bins of the energy spectrum are the same as the main analysis, as well as the covariance matrices. We are performing fits with three oscillation parameters: delta m^2_{41} [eV^2], Ue4, and Umu4. We will look over a 3D grid of parameters from [0.01,100], [0.01,0.5], and [0.01,0.5] respectively. Our grid will test 5 values in these ranges on a log scale (5x5x5 or 125 parameter sets). 
* We want to determine a sensitivity. This means we will pretend our observed data is exactly equal to the null oscillation model. 
* test metric R
* Best fit R
* What values of R are allowed?
* FC Method

Steps:
* The script to run this is in whipping_star and the notebook to make plots is in this repository to show I link the two.
* running on tufts
* making plots

Differences between the tutorial and my studies

**Description of Studies**

Pre-generate oscillation spectra for different Delta m^2

Wilk's theorem sensitivity

Fake data studies (Wilk's theorem)

Data Results (thesis version)

Data Results (updated version for FC)

FC script

**Setting up and running grid jobs**


Many of these also have corresponding grid scripts...
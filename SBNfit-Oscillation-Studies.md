This page contains a description of my oscillation studies in the whipping star repository, in the [Appearance](https://github.com/kmason03/whipping_star/tree/kmason_3plus1/Appearence) folder. They are designed to be run on the Tufts cluster. 

NOTE: Many of the scripts used here were made before Taritree's update. I am working on updating them.

**Tutorial**

Goal of Tutorial: run a toy Feldman-cousins' method and get a toy sensititivty. 

Simple description: 
* general inputs: an energy spectrum histogram for both 1e1p and 1mu1p selections. A combined covariance matrix which contains our systematic uncertainties and shows how energy bins vary together.
* We are going to run with the joint 1e1p + 1mu1p selections and inputs. The bins of the energy spectrum are the same as the main analysis, as well as the covariance matrices. We are performing fits with three oscillation parameters: delta m^2_{41} [eV^2], Ue4, and Umu4. We will look over a 3D grid of parameters from [0.01,100], [0.01,0.5], and [0.01,0.5] respectively. Our grid will test 5 values in these ranges on a log scale (5x5x5 or 125 parameter sets). 
* We want to determine a sensitivity. This means we will pretend our observed data is exactly equal to the null oscillation model. We want to figure out two things. What are the best fit oscillation parameters? What is the agreement with the other parameter sets?
* To accomplish this I use a -2LLH. The parameters which give the lowest -2LLH are the best fit. This is where the minimizer algorithm comes in. Instead of testing only the grid points, this searches the parameter space with finer resolution. -2LLH = ln(det(M_sys)) + (sum over i,j) (N_obs_i-N_exp_i) x M_ij x (N_obs_j-N_exp_j)
* Next we want to compare the -2LLH at each grid point to the best fit value to see if they are also in agreement. This is what I call R. R = -2LLH at grid point - -2LLH at best fit.
* Now we have an R value at every point in parameter space, but how do we interpret them? This is where we use the Feldman Cousins' method. At each grid point throw N fake universes. The possible fake universes are determined by the oscillation parameter and our covariance matrix. For each fake universe, we calculate an R value at the point the universe was thrown from, again using the minimizer to determine best fit. After this is done, in a python notebook I bring all of this togeter. At each grid point we want to determine a 90% confidence R_crit. This is the value which 90% of universes thrown from that point are less than.
* Note: this FC step is the one that is particulary computing heavy and takes a long time to run.
* Finally we compare this R_crit map to our map of R from the sensitivity. If R_sens<R_crit, the oscillation parameters will be allowed if data=null model.

Steps:
* The script to run this is in whipping_star and the notebook to make plots is in this repository to show I link the two.
* First set up the whipping_star repository on Tufts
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
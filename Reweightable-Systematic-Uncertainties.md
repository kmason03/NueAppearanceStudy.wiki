Both of the steps here use the whipping_star directory. Getting the rewieghtable systematics currently only runs on Fermilab. The combination step should run either on Tufts or Fermilab

# Reweightable Systematics


# Combining Detector plus Reweightable covariance matrix

1e1p+1mu1p detvar covariance matrix for the 3+1 joint sterile osc analysis: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/detvar/outputs/covMat_Enu_Tot_bigbin.csv`

Script to combine the matrices [make_total_covar_3plus1.py](https://github.com/kmason03/whipping_star/blob/kmason_3plus1/data/systematics/make_total_covar_3plus1.py). The paths to the inputs are hardcoded. Replace with your version. 

My output root file: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/aux/katieversion_bigbins_tot.SBNcovar.root`
 
Both of the steps here use my branch of [whipping_star](https://github.com/kmason03/whipping_star/tree/kmason_3plus1) directory. Getting the rewieghtable systematics currently only runs on Fermilab. The combination step should run either on Tufts or Fermilab

# Reweightable Systematics

1. Inputs: 
* xml with the selection: `whipping_star/xml/TotalThreePlusOne_full.xml`
* root files input to SBNfit. Mine can be found on tufts `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/selection_rootfiles`

2. Edit the xml. The xml contains info about the bins, POT, extra selection cuts, and oscillation mode. The file paths are hardcoded. Finally, the list of systematics is at the end of the file. One can comment these out to only look at certain systematics. 

Flux:
*   <whitelist>expskin_FluxUnisim</whitelist>
*   <whitelist>horncurrent_FluxUnisim</whitelist>
*   <whitelist>kminus_PrimaryHadronNormalization</whitelist>
*   <whitelist>kplus_PrimaryHadronFeynmanScaling</whitelist>
*   <whitelist>kzero_PrimaryHadronSanfordWang</whitelist>
*   <whitelist>nucleoninexsec_FluxUnisim</whitelist>
*   <whitelist>nucleonqexsec_FluxUnisim</whitelist>
*   <whitelist>nucleontotxsec_FluxUnisim</whitelist>
*   <whitelist>piminus_PrimaryHadronSWCentralSplineVariation</whitelist>
*   <whitelist>pioninexsec_FluxUnisim</whitelist>
*   <whitelist>pionqexsec_FluxUnisim</whitelist>
*   <whitelist>piontotxsec_FluxUnisim</whitelist>
*   <whitelist>piplus_PrimaryHadronSWCentralSplineVariation</whitelist>

Xsec:
*   <whitelist>All_UBGenie</whitelist>
*   <whitelist>XSecShape_CCMEC_UBGenie</whitelist>
*   <whitelist>RPA_CCQE_UBGenie</whitelist>
*   <whitelist>AxFFCCQEshape_UBGenie</whitelist>
*   <whitelist>VecFFCCQEshape_UBGenie</whitelist>
*   <whitelist>DecayAngMEC_UBGenie</whitelist>
*   <whitelist>xsr_scc_Fa3_SCC</whitelist>
*   <whitelist>xsr_scc_Fv3_SCC</whitelist>
*   <whitelist>NormCCCOH_UBGenie</whitelist>
*   <whitelist>NormNCCOH_UBGenie</whitelist>
*   <whitelist>ThetaDelta2NRad_UBGenie</whitelist>
*   <whitelist>Theta_Delta2Npi_UBGenie</whitelist>

Reinteraction:
*   <whitelist>reinteractions_piminus_Geant4</whitelist>
*   <whitelist>reinteractions_piplus_Geant4</whitelist>
*   <whitelist>reinteractions_proton_Geant4</whitelist>

3. Run the script: [DL3plus1_sysgen.cc](https://github.com/kmason03/whipping_star/blob/kmason_3plus1/Appearence/DL3plus1_sysgen.cc) (Assuming you already set up whipping star)
```
cd whipping_star/build/Appearence/
make
./DL3plus1_sys
```

Outputs:
* pdfs with images of matrices and spectra
* <tag>.SBNcovar.root, this is the covariance matrix root file you want to save
* <tag>.SBNspec.root, 1d hists of the selection spectra. I don't use these explicitly, but are a useful cross check.


# Combining Detector plus Reweightable covariance matrix

This step combines the det var systematics with the reweightable systematics in the method used in the oscillation analyses and in the LEE analysis. Also MC stat errors are added.

1e1p+1mu1p detvar covariance matrix for the 3+1 joint sterile osc analysis: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/detvar/outputs/covMat_Enu_Tot_bigbin.csv`

My reweightable systematic file: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/aux/DL_full.SBNcovar_bigbin.root` Other versions testing certain systematics are in the same folder.

Script to combine the matrices [make_total_covar_3plus1.py](https://github.com/kmason03/whipping_star/blob/kmason_3plus1/data/systematics/make_total_covar_3plus1.py). The paths to the inputs are hardcoded. Replace with your version. 

My output root file: `/cluster/tufts/wongjiradlabnu/gen1_oscanalysis/aux/katieversion_bigbins_tot.SBNcovar.root`
 
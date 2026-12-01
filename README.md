# Run on Fossil Fuels
Replication code for the JFE Paper "A Run on Fossil Fuel? Climate Change and Transition Risk" by Michael Barnett.

To derive the results in the paper, there are two main sets of code that need to be run:
- Motivating Empirical Analysis (Section 3 of the paper)
- Numerical Solutions of the Dynamic Model of Climate-Linked Transition Risk (Sections 4–6 of the paper)
   
This repository contains folders for each set of results. I outline the code provided, as well as details about running the code, in order to allow users to replicate the results provided in the paper.

## Section 3: Motivating Empirical Analysis
Results for the empirical analysis require the following code and data:
1. `ClimateTransition_Construction_Monthly_Submit.do`
2. `ROFF_Empirical_DataConstruction_Submit.do` and `ROFF_Empirical_DataConstruction_NoGFC_Submit.do`
   - `ROFF_Empirical_DataConstruction_CSVs` folder
3. `ROFF_Empirical_EventStudy_Submit.do`
4. `ROFF_Empirical_EventStudy_appendix_table_gfc.do`
5. `ROFF_VAR_ClimateTransition_Submit.m`

## Sections 4 - 6: Numerical Solutions of the Dynamic Model of Climate-Linked Transition Risk
There are multiple model specifications solved to derive the numerical results from the model:
1. Calibration
   - `ROFF_Lambda_Calibrate_Submit.m`
   - `ROFF_TFP_Calibrate_Submit.m`
   - `ROFF_EZ_Calibrate_Submit.m`
2. Baseline model
   - Competitive equilibrium, Social Planner's Solution, Partial Internalization; Technology and Tax shocks; Alternative jump intensities
   - `ROFF_JFE_R1_Shell.m` and `ROFF_JFE_R1_Extnd_Submit.sh`
   - `ROFF_JFE_R1_AP_Shell.m` and `ROFF_JFE_R1_AP_Extnd_Submit.sh`
   - `ROFF_JFE_R1_Sims_Comp_Alt.m` and `ROFF_JFE_R1_Sims_Comp_Extnd.m` and `ROFF_JFE_R1_Sims_Comp_Update.m`
3. Extended model with multiple energy inputs
   - `ROFF_3D_OilCoalGreen_SimpleLog.m` and `ROFF_3D_OCG_SimpleLog.sh`
   - `ROFF_3D_OilCoalGreen_AP_SimpleLog.m` and `ROFF_3D_OCG_SimpleLog_AP.sh`
   - `ROFF_3D_OilCoalGreen_SimpleLog_Sims_Comp.m`
4. Impulse response comparison
   - `ROFF_JFE_R1_Shell_Shocks.m` and `ROFF_JFE_R1_05022026_extnd_shocks.sh`
   - `ROFF_JFE_R1_AP_Shell_Shocks.m` and `ROFF_JFE_R1_AP_05022026_extnd_shocks.sh`
   - `ROFF_JFE_Sims_Comp_IRF.m`

## Appendix Material
There are a number of additional results in the appendix...
1. *(Specify cases from above)*
2. *(Specify cases from above)*

## Replicating the Results

In order to replicate the results, you will need to run each of these codes for each of the cases specified in the paper. There are ... empirical specifications, ... baseline model cases, and ... alternative model specifications. 

The code in each set needs to be run in the order listed above, where the "SmartCases" codes are only needed if you'd like to derive solutions with alternative parameter values using existing solutions as initial guesses for the value function.

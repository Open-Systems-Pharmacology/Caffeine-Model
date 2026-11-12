# Building and evaluation of a PBPK model for Caffeine in healthy adults

| Version                                         | x.x-OSPy.y                                                   |
| ----------------------------------------------- | ------------------------------------------------------------ |
| based on *Model Snapshot* and *Evaluation Plan* | https://github.com/esqLABS/Caffeine-Model/releases/tag/vx.x |
| OSP Version                                     | y.y                                                          |
| Qualification Framework Version                 | z.z                                                          |

This evaluation report and the corresponding PK-Sim model snapshot are filed at:

https://github.com/esqLABS/Caffeine-Model/releases

# Table of Contents

 * [1 Introduction](#introduction)
 * [2 Methods](#methods)
   * [2.1 Modeling Strategy](#modeling-strategy)
   * [2.2 Data](#methods-data)
     * [2.2.1 In vitro and physicochemical data ](#invitro-and-physico-chemical-data)
     * [2.2.2 Clinical data ](#clinical-data)
   * [2.3 Model Parameters and Assumptions](#model-parameters-and-assumptions)
     * [2.3.1 Absorption ](#model-parameters-and-assumptions-absorption)
     * [2.3.2 Distribution ](#model-parameters-and-assumptions-distribution)
     * [2.3.3 Metabolism and Elimination ](#model-parameters-and-assumptions-metabolism-and-elimination)
     * [2.3.4 Automated Parameter Identification ](#model-parameters-and-assumptions-parameter-identification)
 * [3 Results and Discussion](#results-and-discussion)
   * [3.1 Final input parameters](#final-input-parameters)
   * [3.2 Diagnostics Plots](#diagnostics-plots)
   * [3.3 Concentration-Time Profiles](#ct-profiles)
     * [3.3.1 Intravenous administration](#ct-profiles-iv)
     * [3.3.2 Oral administration](#ct-profiles-po)
 * [4 Conclusion](#conclusion)
 * [5 References](#main-references)

# 1 Introduction<a id="introduction"></a>

Caffeine (1,3,7-trimethylxanthine) is the most widely consumed behaviorally active substance. Its central stimulant effects are mainly caused by antagonism at adenosine A<sub>1</sub> and A<sub>2A</sub> receptors ([Fredholm 1999](#main-references)).

Caffeine is absorbed rapidly and completely after oral administration. The absolute bioavailability of an oral solution was 108 ± 3.6% (mean ± SEM), and peak plasma concentrations were reached after about 30 minutes ([Blanchard 1983b](#main-references)). Caffeine distributes into all body fluids and crosses all biological membranes ([Arnaud 2011](#main-references)). The volume of distribution at steady state is about 0.6 to 0.7 L/kg ([Lelo 1986a](#main-references)). Caffeine is eliminated almost completely by hepatic metabolism: less than 2% of a dose is excreted unchanged in urine ([Arnaud 2011](#main-references)). The main pathway is *N*3-demethylation to paraxanthine, which accounts for about 80% of caffeine elimination ([Lelo 1986b](#main-references)) and is catalyzed by CYP1A2 ([Arnaud 2011](#main-references)). The elimination half-life varies between about 3 and 10 hours ([Blanchard 1983b](#main-references)). At higher doses, caffeine clearance decreases: after 500 mg, clearance was lower and the half-life longer than after 250 mg ([Kaplan 1997](#main-references)).

Because CYP1A2 dominates its elimination, caffeine is used as a probe substrate for CYP1A2 activity, and the FDA lists caffeine as a sensitive index substrate of CYP1A2 ([FDA 2026](#main-references)).

The herein presented model building and evaluation report evaluates the performance of a PBPK model for caffeine in healthy adults after intravenous and oral administration. The model is intended to be used as a victim drug for CYP1A2-mediated drug-drug interactions.

Model features include:

- metabolism by CYP1A2 (Michaelis-Menten kinetics)
- renal clearance
- passive absorption of dissolved caffeine from the intestine.

The presented caffeine PBPK model as well as the respective evaluation plan and evaluation report are provided at [https://github.com/esqLABS/Caffeine-Model](https://github.com/esqLABS/Caffeine-Model).

# 2 Methods<a id="methods"></a>

## 2.1 Modeling Strategy<a id="modeling-strategy"></a>

The general concept of building a PBPK model has previously been described by Kuepfer et al. ([Kuepfer 2016](#main-references)). Relevant information on anthropometric (height, weight) and physiological parameters (e.g. blood flows, organ volumes, binding protein concentrations, hematocrit, cardiac output) in adults was gathered from the literature and has been previously published ([Willmann 2007](#main-references)). The information was incorporated into PK-Sim® and was used as default values for the simulations in adults.

The applied activity and variability of plasma proteins and active processes that are integrated into PK-Sim® are described in the publicly available PK-Sim® Ontogeny Database Version 7.3 ([PK-Sim Ontogeny Database Version 7.3](#main-references)) or otherwise referenced for the specific process.

A mean PBPK model was built for a typical European female individual (30 years, 60 kg, 163 cm; PK-Sim population "European (ICRP, 2002)"). This individual was used for all simulations. Doses reported per kg body weight were applied to the body weight of this individual. The relative tissue-specific expression of CYP1A2, the enzyme predominantly involved in the metabolism of caffeine, was taken from the PK-Sim expression database (RT-PCR profile, [Nishimura 2003](#main-references)).

Physicochemical properties, plasma protein binding and the renal clearance were taken from the literature. The source of the Michaelis-Menten parameters of CYP1A2 is unclear (see [Section 2.2](#methods-data) and [Section 2.3](#model-parameters-and-assumptions)). The only parameter estimated by fitting is the specific intestinal permeability ([Section 2.3.4](#model-parameters-and-assumptions-parameter-identification)).

The model was evaluated by simulating clinical studies with single intravenous doses of 3 and 5 mg/kg and single oral doses of 250 mg, 500 mg, 3.3 mg/kg and 5 mg/kg, and by comparing the simulated plasma concentration-time profiles with the observed data. Because the clinical data used for the fit of the intestinal permeability are not documented, the studies are not divided into training and test data in this report.

Details about input data (physicochemical, *in vitro* and clinical) can be found in [Section 2.2](#methods-data).

Details about the structural model and its parameters can be found in [Section 2.3](#model-parameters-and-assumptions).

## 2.2 Data<a id="methods-data"></a>

### 2.2.1 In vitro and physicochemical data <a id="invitro-and-physico-chemical-data"></a>

A literature search was performed to collect available information on physicochemical properties and *in vitro* data of caffeine. The obtained information is summarized in the table below.

| **Parameter**                          | **Unit**                                   | **Value**         | Source                                | **Description**                                              |
| :------------------------------------- | ------------------------------------------ | ----------------- | ------------------------------------- | ------------------------------------------------------------ |
| MW                                     | g/mol                                      | 194.19            | [PubChem CID 2519](#main-references)  | Molecular weight                                             |
| pK<sub>a</sub>                         |                                            | 0.7               | [Svorc 2013](#main-references)        | Acid dissociation constant of the conjugate acid (caffeine cation); compound type: base |
| Solubility                             | mg/mL                                      | 21.6 (water, 25 °C) | [Yalkowsky 2010](#main-references)  | Aqueous solubility                                           |
| logP                                   |                                            | -0.07             | [Hansch 1995](#main-references)       | Partition coefficient between octanol and water              |
| fu                                     | %                                          | 70                | [Lelo 1986a](#main-references)        | Fraction unbound in plasma                                   |
| V<sub>max</sub>, K<sub>m</sub> CYP1A2  | pmol/min/mg microsomal protein,<br />µmol/L | 109<br />14.7     | unclear<sup>*</sup>                   | CYP1A2 Michaelis-Menten kinetics in human liver microsomes   |
| CL<sub>R</sub>                         | mL/min/kg                                  | 0.0103            | [Birkett 1991](#main-references)      | Renal plasma clearance (with fu = 70%)                       |

<sup>*</sup> The values are stored in the caffeine compound without a source, and no publication reporting this pair of values was found. The source is tracked in [issue #2](https://github.com/esqLABS/Caffeine-Model/issues/2).

### 2.2.2 Clinical data <a id="clinical-data"></a>

A literature search was performed to collect available clinical data on caffeine in healthy adults. The following studies were simulated and compared with the respective observed plasma concentrations:

| Publication                                                  | Arm / Treatment / Information used                           |
| :----------------------------------------------------------- | :----------------------------------------------------------- |
| [Wahlländer 1989](#main-references)                          | Healthy male volunteers (n = 8), single intravenous dose of 3 mg/kg (control phase without antimycotic). Simulated as 10-minute infusion<sup>a</sup> |
| [Blanchard 1983a](#main-references) or [Blanchard 1983b](#main-references)<sup>b</sup> | Healthy young men, single dose of 5 mg/kg as intravenous infusion over 30 minutes |
| [Blanchard 1983a](#main-references) or [Blanchard 1983b](#main-references)<sup>b</sup> | Healthy young men, single oral dose of 5 mg/kg as aqueous solution |
| [Kaplan 1997](#main-references)                              | Healthy volunteers (n = 12), single oral doses of 250 mg and 500 mg (crossover) |
| [Cysneiros 2007](#main-references)                           | Healthy volunteers, single oral doses of 250 mg and 500 mg, each combined with placebo instead of zolpidem<sup>a</sup> |
| [Maish 1996](#main-references)                               | Healthy normotensive volunteers (n = 10), single oral dose of 3.3 mg/kg taken with water, with grapefruit juice, and with multiple doses of grapefruit juice (n = 6)<sup>c</sup> |

<sup>a</sup> The infusion duration in Wahlländer 1989 and the digitized study arms of Cysneiros 2007 are to be confirmed ([issue #5](https://github.com/esqLABS/Caffeine-Model/issues/5)).

<sup>b</sup> The observed data sets are named "Blanchard_1982". The exact publication is to be confirmed; both candidate publications report 5 mg/kg caffeine as oral solution and as intravenous infusion ([issue #3](https://github.com/esqLABS/Caffeine-Model/issues/3)).

<sup>c</sup> Grapefruit juice had no effect on caffeine pharmacokinetics ([Maish 1996](#main-references)), so all three phases are compared with the same simulation. The data sets are assumed to be, in this order, caffeine with water (`Maish_et_al-1996.Caffeine.3.3mgkg.1`), with single-dose grapefruit juice (`.2`) and with multiple-dose grapefruit juice (`.3`). This assignment is to be confirmed ([issue #4](https://github.com/esqLABS/Caffeine-Model/issues/4)).

## 2.3 Model Parameters and Assumptions<a id="model-parameters-and-assumptions"></a>

### 2.3.1 Absorption <a id="model-parameters-and-assumptions-absorption"></a>

All oral doses were simulated as a solution (formulation "Solution", dissolved drug), with the PK-Sim default volume of water of 3.5 mL/kg. Given the high aqueous solubility of caffeine (21.6 g/L, see [Section 2.2](#methods-data)), dissolution was assumed not to limit absorption. The measured solubility in water at 25 °C was assigned to a reference pH of 7.

The model parameter `Specific intestinal permeability (transcellular)` was estimated by fitting (see [Section 2.3.4](#model-parameters-and-assumptions-parameter-identification)).

### 2.3.2 Distribution <a id="model-parameters-and-assumptions-distribution"></a>

Caffeine is weakly bound to plasma proteins. A value of 0.7 was used for `Fraction unbound (plasma, reference value)` ([Lelo 1986a](#main-references)), with albumin as binding partner.

Lipophilicity was set to the experimental logP of -0.07 ([Hansch 1995](#main-references)). Caffeine was modeled as a base with a pK<sub>a</sub> of 0.7 ([Svorc 2013](#main-references)), so it is uncharged at physiological pH.

Organ-plasma partition coefficients and cellular permeabilities were calculated with the PK-Sim standard methods (`PK-Sim Standard` for both).

### 2.3.3 Metabolism and Elimination <a id="model-parameters-and-assumptions-metabolism-and-elimination"></a>

Two elimination pathways were implemented in the model:

* metabolism by CYP1A2 with Michaelis-Menten kinetics
* renal clearance.

CYP1A2 metabolism was implemented with an *in vitro* V<sub>max</sub> of 109 pmol/min/mg microsomal protein and a K<sub>m</sub> of 14.7 µmol/L. The source of both values is unclear ([issue #2](https://github.com/esqLABS/Caffeine-Model/issues/2)). PK-Sim converts the *in vitro* V<sub>max</sub> to a catalytic rate constant (`kcat`) of 1.01 min<sup>-1</sup>, using the default CYP1A2 content in liver microsomes of 108 pmol/mg microsomal protein.

The CYP1A2 expression profile is based on high-sensitivity real-time RT-PCR ([Nishimura 2003](#main-references)). Absolute tissue-specific expressions were obtained by considering the respective absolute concentration in the liver. The PK-Sim database provides a default reference concentration of 1.8 µmol/L for CYP1A2 (compare [Rodrigues 1999](#main-references) and assume 40 mg microsomal protein per gram liver).

With a K<sub>m</sub> of 14.7 µmol/L, CYP1A2 metabolism becomes partly saturated at the plasma concentrations reached after the doses simulated here (up to about 75 µmol/L after 500 mg). This is in line with the reduced clearance observed after 500 mg compared with 250 mg ([Kaplan 1997](#main-references)).

Renal excretion was implemented as a renal plasma clearance of 0.0103 mL/min/kg, measured at a fraction unbound of 0.7 ([Birkett 1991](#main-references)). Birkett and Miners reported that caffeine is reabsorbed in the renal tubule to equilibrium with unbound caffeine in plasma, so renal clearance depends on urine flow and is small. Glomerular filtration was not implemented as a separate process.

### 2.3.4 Automated Parameter Identification <a id="model-parameters-and-assumptions-parameter-identification"></a>

The following parameter was estimated by fitting. The clinical data used for the fit are not documented.

| Model Parameter                                      | Optimized Value | Unit |
| ---------------------------------------------------- | --------------- | ---- |
| `Specific intestinal permeability (transcellular)`   | 2.97E-07        | cm/s |

All other parameters were taken from the literature or from the PK-Sim database, except the CYP1A2 Michaelis-Menten parameters, whose source is unclear.

# 3 Results and Discussion<a id="results-and-discussion"></a>

The PBPK model for caffeine was developed and evaluated with clinical pharmacokinetic data.

The model was evaluated covering data from studies including in particular

* intravenous infusions and oral administrations (solution).
* a dose range of 3 to 5 mg/kg (intravenous) and 250 to 500 mg or 3.3 to 5 mg/kg (oral).

The model quantifies metabolism via CYP1A2 and renal clearance.

The next sections show:

1. the final model input parameters for the building blocks: [Section 3.1](#final-input-parameters).
2. the overall goodness of fit: [Section 3.2](#diagnostics-plots).
3. simulated vs. observed concentration-time profiles for all clinical studies, after intravenous and oral administration: [Section 3.3](#ct-profiles).

## 3.1 Final input parameters<a id="final-input-parameters"></a>

The compound parameter values of the final PBPK model are illustrated below.

The compound also contains the intestinal permeability alternative `Caffeine_mouse_PO`. It is not used by any simulation in this report.

### Compound: Caffeine

#### Parameters

Name                                             | Value                 | Value Origin                                                                                                                                                                  | Alternative       | Default
------------------------------------------------ | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | -------
Solubility at reference pH                       | 21600 mg/l            |                                                                                                                                                                               | Water solubility  | True   
Reference pH                                     | 7                     |                                                                                                                                                                               | Water solubility  | True   
Lipophilicity                                    | -0.07 Log Units       | Publication-Unknown-Hansch, C., Leo, A., D. Hoekman. Exploring QSAR - Hydrophobic, Electronic, and Steric Constants. Washington, DC: American Chemical Society., 1995., p. 44 | DrugBank          | True   
Fraction unbound (plasma, reference value)       | 0.7                   | Publication-Unknown-Lelo et al. 1986                                                                                                                                          | Lelo et al. 1986  | True   
Specific intestinal permeability (transcellular) | 2.972939024E-07 cm/s  |                                                                                                                                                                               | Caffeine_human_PO | True   
Specific intestinal permeability (transcellular) | 1.1891756096E-06 cm/s |                                                                                                                                                                               | Caffeine_mouse_PO | False  
Is small molecule                                | Yes                   |                                                                                                                                                                               |                   |        
Molecular weight                                 | 194.2 g/mol           |                                                                                                                                                                               |                   |        
Plasma protein binding partner                   | Albumin               |                                                                                                                                                                               |                   |        

#### Calculation methods

Name                    | Value          
----------------------- | ---------------
Partition coefficients  | PK-Sim Standard
Cellular permeabilities | PK-Sim Standard

#### Processes

##### Metabolizing Enzyme: CYP1A2-MM

Molecule: CYP1A2

###### Parameters

Name                               | Value                        | Value Origin
---------------------------------- | ---------------------------- | ------------:
In vitro Vmax for liver microsomes | 109 pmol/min/mg mic. protein |             
Km                                 | 14.7 µmol/l                  |             

##### Systemic Process: Renal Clearances-Birkett and Miners 1991

Species: Human

###### Parameters

Name                          | Value                | Value Origin
----------------------------- | -------------------- | ------------:
Fraction unbound (experiment) | 0.7                  |             
Plasma clearance              | 0.01033051 ml/min/kg |             

### Formulation: Solution

Type: Dissolved

## 3.2 Diagnostics Plots<a id="diagnostics-plots"></a>

Below you find the goodness-of-fit visual diagnostic plots for the PBPK model performance of all data presented in [Section 2.2.2](#clinical-data).

The first plot shows observed versus simulated plasma concentration, the second residuals versus time.

The geometric mean fold error (GMFE) of all simulated versus observed plasma concentrations is 1.27 (1.20 after intravenous and 1.30 after oral administration). The largest deviations occur at 24 hours after oral administration, where the observed concentrations of Maish 1996 and Cysneiros 2007 are higher than simulated (see [Section 3.3](#ct-profiles)).

<a id="table-3-1"></a>

**Table 3-1: GMFE for Goodness of fit plot for concentration in plasma**

|Group                      |GMFE |
|:--------------------------|:----|
|Intravenous administration |1.20 |
|Oral administration        |1.30 |
|All                        |1.27 |

<br>
<br>

<a id="figure-3-1"></a>

![](images/006_section_results-and-discussion/008_section_diagnostics-plots/2_gof_plot_predictedVsObserved.png)

**Figure 3-1: Goodness of fit plot for concentration in plasma**

<br>
<br>

<a id="figure-3-2"></a>

![](images/006_section_results-and-discussion/008_section_diagnostics-plots/3_gof_plot_residualsOverTime.png)

**Figure 3-2: Goodness of fit plot for concentration in plasma**

<br>
<br>

## 3.3 Concentration-Time Profiles<a id="ct-profiles"></a>

Simulated versus observed concentration-time profiles of all data listed in [Section 2.2.2](#clinical-data) are presented below.

### 3.3.1 Intravenous administration<a id="ct-profiles-iv"></a>

After the 5 mg/kg infusion over 30 minutes (Blanchard), the simulation describes the observed concentrations from the end of the infusion up to 16 hours. During the infusion, the simulated concentrations are about 1.4 to 1.6 times higher than observed. After the 3 mg/kg dose ([Wahlländer 1989](#main-references)), the simulated decline is faster than observed: from 4 hours onward the simulated concentrations are below the observed values, and at 10 hours the simulation is about one third lower than the observed mean.

<a id="figure-3-3"></a>

![](images/006_section_results-and-discussion/009_section_ct-profiles/010_section_ct-profiles-iv/1_time_profile_plot_Caffeine_Caffeine_IV_infusion_3_mg_per_KG.png)

**Figure 3-3: Time Profile Analysis**

<br>
<br>

<a id="figure-3-4"></a>

![](images/006_section_results-and-discussion/009_section_ct-profiles/010_section_ct-profiles-iv/2_time_profile_plot_Caffeine_Caffeine_IV_infusion_5_mg_per_KG.png)

**Figure 3-4: Time Profile Analysis**

<br>
<br>

### 3.3.2 Oral administration<a id="ct-profiles-po"></a>

The model describes the rapid absorption of caffeine after all oral doses. The simulated time to peak concentration is 0.6 hours in all studies, which matches the observed peaks at 0.5 to 1 hour in Blanchard, Kaplan 1997 and Maish 1996. In Cysneiros 2007, the observed mean concentrations rise more slowly and peak later (1 hour after 250 mg, 2.5 hours after 500 mg), so the simulation overestimates the concentrations in the first hour.

The profile after 5 mg/kg (Blanchard) is well described up to 15 hours. After 250 mg and 500 mg, the simulated concentrations between 4 and 8 hours are higher than observed in Kaplan 1997 (up to about 1.3-fold after 250 mg and 1.6-fold after 500 mg). After 500 mg, Cysneiros 2007 shows the same trend (about 1.2-fold). The larger deviation after the higher dose may indicate that the simulated CYP1A2 metabolism saturates more than observed in these studies.

The model underpredicts the terminal phase in two studies. In Maish 1996 (3.3 mg/kg), the observed concentrations are higher than simulated from 4 hours onward, and at 24 hours they are about 3 to 5 times higher than simulated in all three phases. In Cysneiros 2007, the concentrations at 24 hours are about 2 (500 mg) and 5 (250 mg) times higher than simulated. Caffeine was already measurable before dosing in Cysneiros 2007 (about 1 to 2 µmol/L), which may indicate caffeine intake before the study. The slower elimination in these studies is within the large interindividual variability of caffeine elimination (half-lives of about 3 to 10 hours, [Blanchard 1983b](#main-references)), which a single mean individual does not represent.

<a id="figure-3-5"></a>

![](images/006_section_results-and-discussion/009_section_ct-profiles/011_section_ct-profiles-po/3_time_profile_plot_Caffeine_Caffeine_PO_250_mg.png)

**Figure 3-5: Time Profile Analysis**

<br>
<br>

<a id="figure-3-6"></a>

![](images/006_section_results-and-discussion/009_section_ct-profiles/011_section_ct-profiles-po/4_time_profile_plot_Caffeine_Caffeine_PO_500_mg.png)

**Figure 3-6: Time Profile Analysis**

<br>
<br>

<a id="figure-3-7"></a>

![](images/006_section_results-and-discussion/009_section_ct-profiles/011_section_ct-profiles-po/5_time_profile_plot_Caffeine_Caffeine_PO_wgt_3_mg_per_kg.png)

**Figure 3-7: Time Profile Analysis**

<br>
<br>

<a id="figure-3-8"></a>

![](images/006_section_results-and-discussion/009_section_ct-profiles/011_section_ct-profiles-po/6_time_profile_plot_Caffeine_Caffeine_PO_wgt_5_mg_per_KG.png)

**Figure 3-8: Time Profile Analysis**

<br>
<br>

# 4 Conclusion<a id="conclusion"></a>

The herein presented PBPK model describes the pharmacokinetics of caffeine in healthy adults after single intravenous doses of 3 and 5 mg/kg and single oral doses of 250 to 500 mg and 3.3 to 5 mg/kg. The GMFE of all simulated versus observed plasma concentrations is 1.27.

The model describes absorption, peak concentrations and the elimination phase up to about 8 to 16 hours. It underpredicts the concentrations at 24 hours in two oral studies and the late concentrations after the 3 mg/kg intravenous dose, which reflects the large interindividual variability of caffeine elimination that a mean individual does not cover. It overpredicts the concentrations 4 to 8 hours after 500 mg in Kaplan 1997.

Elimination in the model is driven by CYP1A2 metabolism, which makes the model a candidate victim drug for the investigation of CYP1A2-mediated drug-drug interactions. Its performance in drug-drug interaction simulations is not evaluated in this report. Before such use, the open points on the sources of the CYP1A2 Michaelis-Menten parameters and of some clinical data sets should be resolved ([issues of the model repository](https://github.com/esqLABS/Caffeine-Model/issues)).

# 5 References<a id="main-references"></a>

**Arnaud 2011** Arnaud MJ. Pharmacokinetics and metabolism of natural methylxanthines in animal and man. Handb Exp Pharmacol. 2011;(200):33-91. doi: 10.1007/978-3-642-13443-2_3.

**Birkett 1991** Birkett DJ, Miners JO. Caffeine renal clearance and urine caffeine concentrations during steady state dosing. Implications for monitoring caffeine intake during sports events. Br J Clin Pharmacol. 1991 Apr;31(4):405-8. doi: 10.1111/j.1365-2125.1991.tb05553.x.

**Blanchard 1983a** Blanchard J, Sawers SJ. Comparative pharmacokinetics of caffeine in young and elderly men. J Pharmacokinet Biopharm. 1983 Apr;11(2):109-26. doi: 10.1007/BF01061844.

**Blanchard 1983b** Blanchard J, Sawers SJ. The absolute bioavailability of caffeine in man. Eur J Clin Pharmacol. 1983;24(1):93-8. doi: 10.1007/BF00613933.

**Cysneiros 2007** Cysneiros RM, Farkas D, Harmatz JS, von Moltke LL, Greenblatt DJ. Pharmacokinetic and pharmacodynamic interactions between zolpidem and caffeine. Clin Pharmacol Ther. 2007;82(1):54-62. doi: 10.1038/sj.clpt.6100211.

**FDA 2026** U.S. Food and Drug Administration. For Healthcare Professionals: FDA's Examples of Drugs that Interact with CYP Enzymes and Transporter Systems. Content current as of 05/29/2026 ([https://www.fda.gov/drugs/drug-interactions-labeling/healthcare-professionals-fdas-examples-drugs-interact-cyp-enzymes-and-transporter-systems](https://www.fda.gov/drugs/drug-interactions-labeling/healthcare-professionals-fdas-examples-drugs-interact-cyp-enzymes-and-transporter-systems)).

**Fredholm 1999** Fredholm BB, Bättig K, Holmén J, Nehlig A, Zvartau EE. Actions of caffeine in the brain with special reference to factors that contribute to its widespread use. Pharmacol Rev. 1999 Mar;51(1):83-133.

**Hansch 1995** Hansch C, Leo A, Hoekman D. Exploring QSAR: Hydrophobic, Electronic, and Steric Constants. Washington, DC: American Chemical Society; 1995. p. 44.

**Kaplan 1997** Kaplan GB, Greenblatt DJ, Ehrenberg BL, Goddard JE, Cotreau MM, Harmatz JS, Shader RI. Dose-dependent pharmacokinetics and psychomotor effects of caffeine in humans. J Clin Pharmacol. 1997 Aug;37(8):693-703. doi: 10.1002/j.1552-4604.1997.tb04356.x.

**Kuepfer 2016** Kuepfer L, Niederalt C, Wendl T, Schlender JF, Willmann S, Lippert J, Block M, Eissing T, Teutonico D. Applied Concepts in PBPK Modeling: How to Build a PBPK/PD Model. CPT Pharmacometrics Syst Pharmacol. 2016 Oct;5(10):516-531. doi: 10.1002/psp4.12134.

**Lelo 1986a** Lelo A, Birkett DJ, Robson RA, Miners JO. Comparative pharmacokinetics of caffeine and its primary demethylated metabolites paraxanthine, theobromine and theophylline in man. Br J Clin Pharmacol. 1986 Aug;22(2):177-82. doi: 10.1111/j.1365-2125.1986.tb05246.x.

**Lelo 1986b** Lelo A, Miners JO, Robson RA, Birkett DJ. Quantitative assessment of caffeine partial clearances in man. Br J Clin Pharmacol. 1986 Aug;22(2):183-6. doi: 10.1111/j.1365-2125.1986.tb05247.x.

**Maish 1996** Maish WA, Hampton EM, Whitsett TL, Shepard JD, Lovallo WR. Influence of grapefruit juice on caffeine pharmacokinetics and pharmacodynamics. Pharmacotherapy. 1996;16(6):1046-52.

**Nishimura 2003** Nishimura M, Yaguti H, Yoshitsugu H, Naito S, Satoh T. Tissue distribution of mRNA expression of human cytochrome P450 isoforms assessed by high-sensitivity real-time reverse transcription PCR. Yakugaku Zasshi. 2003 May;123(5):369-75. doi: 10.1248/yakushi.123.369.

**PK-Sim Ontogeny Database Version 7.3** ([https://github.com/Open-Systems-Pharmacology/OSPSuite.Documentation/blob/38cf71b384cfc25cfa0ce4d2f3addfd32757e13b/PK-Sim%20Ontogeny%20Database%20Version%207.3.pdf](https://github.com/Open-Systems-Pharmacology/OSPSuite.Documentation/blob/38cf71b384cfc25cfa0ce4d2f3addfd32757e13b/PK-Sim%20Ontogeny%20Database%20Version%207.3.pdf))

**PubChem CID 2519** National Center for Biotechnology Information. PubChem Compound Summary for CID 2519, Caffeine ([https://pubchem.ncbi.nlm.nih.gov/compound/2519](https://pubchem.ncbi.nlm.nih.gov/compound/2519)).

**Rodrigues 1999** Rodrigues AD. Integrated cytochrome P450 reaction phenotyping: attempting to bridge the gap between cDNA-expressed cytochromes P450 and native human liver microsomes. Biochem Pharmacol. 1999 Mar 1;57(5):465-80. doi: 10.1016/s0006-2952(98)00268-8.

**Svorc 2013** Svorc L. Determination of caffeine: a comprehensive review on electrochemical methods. Int J Electrochem Sci. 2013;8:5755-5773.

**Wahlländer 1989** Wahlländer A, Paumgartner G. Effect of ketoconazole and terbinafine on the pharmacokinetics of caffeine in healthy volunteers. Eur J Clin Pharmacol. 1989;37(3):279-83. doi: 10.1007/BF00679784.

**Willmann 2007** Willmann S, Höhn K, Edginton A, Sevestre M, Solodenko J, Weiss W, Lippert J, Schmitt W. Development of a physiology-based whole-body population model for assessing the influence of individual variability on the pharmacokinetics of drugs. J Pharmacokinet Pharmacodyn. 2007;34(3):401-31.

**Yalkowsky 2010** Yalkowsky SH, He Y, Jain P. Handbook of Aqueous Solubility Data. 2nd ed. Boca Raton, FL: CRC Press; 2010. p. 506. Cited via the Hazardous Substances Data Bank in [PubChem CID 2519](#main-references).


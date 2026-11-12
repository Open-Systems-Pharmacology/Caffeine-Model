### Absorption <a id="model-parameters-and-assumptions-absorption"></a>

All oral doses were simulated as a solution (formulation "Solution", dissolved drug), with the PK-Sim default volume of water of 3.5 mL/kg. Given the high aqueous solubility of caffeine (21.6 g/L, see [Section 2.2](#methods-data)), dissolution was assumed not to limit absorption. The measured solubility in water at 25 °C was assigned to a reference pH of 7.

The model parameter `Specific intestinal permeability (transcellular)` was estimated by fitting (see [Section 2.3.4](#model-parameters-and-assumptions-parameter-identification)).

### Distribution <a id="model-parameters-and-assumptions-distribution"></a>

Caffeine is weakly bound to plasma proteins. A value of 0.7 was used for `Fraction unbound (plasma, reference value)` ([Lelo 1986a](#main-references)), with albumin as binding partner.

Lipophilicity was set to the experimental logP of -0.07 ([Hansch 1995](#main-references)). Caffeine was modeled as a base with a pK<sub>a</sub> of 0.7 ([Svorc 2013](#main-references)), so it is uncharged at physiological pH.

Organ-plasma partition coefficients and cellular permeabilities were calculated with the PK-Sim standard methods (`PK-Sim Standard` for both).

### Metabolism and Elimination <a id="model-parameters-and-assumptions-metabolism-and-elimination"></a>

Two elimination pathways were implemented in the model:

* metabolism by CYP1A2 with Michaelis-Menten kinetics
* renal clearance.

CYP1A2 metabolism was implemented with an *in vitro* V<sub>max</sub> of 109 pmol/min/mg microsomal protein and a K<sub>m</sub> of 14.7 µmol/L. The source of both values is unclear ([issue #2](https://github.com/esqLABS/Caffeine-Model/issues/2)). PK-Sim converts the *in vitro* V<sub>max</sub> to a catalytic rate constant (`kcat`) of 1.01 min<sup>-1</sup>, using the default CYP1A2 content in liver microsomes of 108 pmol/mg microsomal protein.

The CYP1A2 expression profile is based on high-sensitivity real-time RT-PCR ([Nishimura 2003](#main-references)). Absolute tissue-specific expressions were obtained by considering the respective absolute concentration in the liver. The PK-Sim database provides a default reference concentration of 1.8 µmol/L for CYP1A2 (compare [Rodrigues 1999](#main-references) and assume 40 mg microsomal protein per gram liver).

With a K<sub>m</sub> of 14.7 µmol/L, CYP1A2 metabolism becomes partly saturated at the plasma concentrations reached after the doses simulated here (up to about 75 µmol/L after 500 mg). This is in line with the reduced clearance observed after 500 mg compared with 250 mg ([Kaplan 1997](#main-references)).

Renal excretion was implemented as a renal plasma clearance of 0.0103 mL/min/kg, measured at a fraction unbound of 0.7 ([Birkett 1991](#main-references)). Birkett and Miners reported that caffeine is reabsorbed in the renal tubule to equilibrium with unbound caffeine in plasma, so renal clearance depends on urine flow and is small. Glomerular filtration was not implemented as a separate process.

### Automated Parameter Identification <a id="model-parameters-and-assumptions-parameter-identification"></a>

The following parameter was estimated by fitting. The clinical data used for the fit are not documented.

| Model Parameter                                      | Optimized Value | Unit |
| ---------------------------------------------------- | --------------- | ---- |
| `Specific intestinal permeability (transcellular)`   | 2.97E-07        | cm/s |

All other parameters were taken from the literature or from the PK-Sim database, except the CYP1A2 Michaelis-Menten parameters, whose source is unclear.

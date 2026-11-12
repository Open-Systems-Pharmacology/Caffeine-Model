### In vitro and physicochemical data <a id="invitro-and-physico-chemical-data"></a>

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

### Clinical data <a id="clinical-data"></a>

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

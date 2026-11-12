# Caffeine-Model
Whole-body PBPK model of caffeine.

<a title="Caffeine" href="https://commons.wikimedia.org/wiki/File:Caffeine_structure.svg"><img width="128" alt="Caffeine structure" src="https://upload.wikimedia.org/wikipedia/commons/8/8c/Caffeine_structure.svg"></a>

This repository contains:

- a [PK-Sim snapshot (*.json) file](https://docs.open-systems-pharmacology.org/working-with-pk-sim/pk-sim-documentation/importing-exporting-project-data-models#exporting-project-to-snapshot-loading-project-from-snapshot) of the current PBPK model
- static content (e.g. text blocks, *.md files) as inputs for an evaluation plan
- an evaluation plan (evaluation_plan.json) to create an evaluation report using the snapshot and static text blocks to display the performance of the model

**The latest release of the snapshot of the model, the evaluation plan and the static content can be found [here](../../releases/latest).**

This caffeine model is intended to be used as victim drug in CYP1A2-mediated drug-drug interactions (DDI).

The model describes caffeine elimination by CYP1A2 metabolism (Michaelis-Menten kinetics) and renal clearance [[1](#references)]. It has been evaluated by simulating published clinical studies with single intravenous doses of 3 and 5 mg/kg [[2](#references), [3](#references)] and single oral doses of 250 mg, 500 mg, 3.3 mg/kg and 5 mg/kg [[3](#references), [4](#references), [5](#references), [6](#references)], and comparing the simulations with the observed plasma concentrations. Open points on parameter and data sources are tracked in the [issues](../../issues).

## Code of conduct

Everyone interacting in the Open Systems Pharmacology community (codebases, issue trackers, chat rooms, mailing lists etc...) is expected to follow the Open Systems Pharmacology [code of conduct](https://github.com/Open-Systems-Pharmacology/Suite/blob/master/CODE_OF_CONDUCT.md#contributor-covenant-code-of-conduct).

## Contribution

We encourage contribution to the Open Systems Pharmacology community. Before getting started please read the [contribution guidelines](https://github.com/Open-Systems-Pharmacology/Suite/blob/master/CONTRIBUTING.md#ways-to-contribute). If you are contributing code, please be familiar with the [coding standard](https://github.com/Open-Systems-Pharmacology/Suite/blob/master/CODING_STANDARDS.md#visual-studio-settings).

## License

The model code is distributed under the [GPLv2 License](https://github.com/Open-Systems-Pharmacology/Suite/blob/develop/LICENSE).

## References

[1] [Birkett DJ, Miners JO. Caffeine renal clearance and urine caffeine concentrations during steady state dosing. Implications for monitoring caffeine intake during sports events. Br J Clin Pharmacol (1991)](https://doi.org/10.1111/j.1365-2125.1991.tb05553.x)

[2] [Wahlländer A, Paumgartner G. Effect of ketoconazole and terbinafine on the pharmacokinetics of caffeine in healthy volunteers. Eur J Clin Pharmacol (1989)](https://doi.org/10.1007/BF00679784)

[3] Blanchard J, Sawers SJ (1983): the data sets are taken from either [Comparative pharmacokinetics of caffeine in young and elderly men. J Pharmacokinet Biopharm (1983)](https://doi.org/10.1007/BF01061844) or [The absolute bioavailability of caffeine in man. Eur J Clin Pharmacol (1983)](https://doi.org/10.1007/BF00613933); the exact source is to be confirmed.

[4] [Kaplan GB, Greenblatt DJ, Ehrenberg BL, Goddard JE, Cotreau MM, Harmatz JS, Shader RI. Dose-dependent pharmacokinetics and psychomotor effects of caffeine in humans. J Clin Pharmacol (1997)](https://doi.org/10.1002/j.1552-4604.1997.tb04356.x)

[5] [Cysneiros RM, Farkas D, Harmatz JS, von Moltke LL, Greenblatt DJ. Pharmacokinetic and pharmacodynamic interactions between zolpidem and caffeine. Clin Pharmacol Ther (2007)](https://doi.org/10.1038/sj.clpt.6100211)

[6] [Maish WA, Hampton EM, Whitsett TL, Shepard JD, Lovallo WR. Influence of grapefruit juice on caffeine pharmacokinetics and pharmacodynamics. Pharmacotherapy (1996)](https://pubmed.ncbi.nlm.nih.gov/8947977/)

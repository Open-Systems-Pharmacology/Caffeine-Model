The general concept of building a PBPK model has previously been described by Kuepfer et al. ([Kuepfer 2016](#main-references)). Relevant information on anthropometric (height, weight) and physiological parameters (e.g. blood flows, organ volumes, binding protein concentrations, hematocrit, cardiac output) in adults was gathered from the literature and has been previously published ([Willmann 2007](#main-references)). The information was incorporated into PK-Sim® and was used as default values for the simulations in adults.

The applied activity and variability of plasma proteins and active processes that are integrated into PK-Sim® are described in the publicly available PK-Sim® Ontogeny Database Version 7.3 ([PK-Sim Ontogeny Database Version 7.3](#main-references)) or otherwise referenced for the specific process.

A mean PBPK model was built for a typical European female individual (30 years, 60 kg, 163 cm; PK-Sim population "European (ICRP, 2002)"). This individual was used for all simulations. Doses reported per kg body weight were applied to the body weight of this individual. The relative tissue-specific expression of CYP1A2, the enzyme predominantly involved in the metabolism of caffeine, was taken from the PK-Sim expression database (RT-PCR profile, [Nishimura 2003](#main-references)).

Physicochemical properties, plasma protein binding and the renal clearance were taken from the literature. The source of the Michaelis-Menten parameters of CYP1A2 is unclear (see [Section 2.2](#methods-data) and [Section 2.3](#model-parameters-and-assumptions)). The only parameter estimated by fitting is the specific intestinal permeability ([Section 2.3.4](#model-parameters-and-assumptions-parameter-identification)).

The model was evaluated by simulating clinical studies with single intravenous doses of 3 and 5 mg/kg and single oral doses of 250 mg, 500 mg, 3.3 mg/kg and 5 mg/kg, and by comparing the simulated plasma concentration-time profiles with the observed data. Because the clinical data used for the fit of the intestinal permeability are not documented, the studies are not divided into training and test data in this report.

Details about input data (physicochemical, *in vitro* and clinical) can be found in [Section 2.2](#methods-data).

Details about the structural model and its parameters can be found in [Section 2.3](#model-parameters-and-assumptions).

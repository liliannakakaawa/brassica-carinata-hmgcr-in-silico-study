# Methods and parameters

This document records the computational workflow used in the study. Values are included where documented or confirmed. Settings that were not retained are identified as not recorded.

## 1. Study target and protein preparation

- **Target:** Human 3-hydroxy-3-methylglutaryl-coenzyme A reductase (HMG-CoA reductase)
- **PDB identifier:** 1HW9
- **Original structure file:** `1HW9_original.pdb`
- **Prepared structure file:** `HMGCoA_clean.pdb`
- **Preparation software:** PyMOL 3.1.8
- **Preparation steps:** Water molecules, the co-crystallised ligand, and other heteroatoms were removed; polar hydrogen atoms were added.
- **Binding-site reference:** The co-crystallised ligand in 1HW9 was used to identify the binding region for docking.

## 2. Ligand selection and preparation

- **Compounds:** Eleven phytochemicals selected from the reported *Brassica carinata* microgreen GC–MS profile.
- **Reference compound:** Atorvastatin.
- **Structure source:** PubChem.
- **Downloaded structure format:** SDF.
- **Preparation software:** PyRx 0.8 and Open Babel.
- **Preparation workflow:** Ligand structures were energy-minimised and converted to PDBQT format for docking.
- **Force field and minimisation parameters:** Exact settings were not recorded in the available project notes.

## 3. Molecular docking

- **Docking engine:** AutoDock Vina.
- **Interface:** PyRx 0.8.
- **Target:** Prepared human HMG-CoA reductase structure, PDB 1HW9.
- **Grid centre:** X = 7.8347; Y = -14.846; Z = 12.6224.
- **Grid dimensions:** 25 × 25 × 25 Å.
- **Binding-site selection:** The binding region was identified with reference to the co-crystallised ligand in the 1HW9 structure.
- **Pose selection/reporting:** The most negative predicted binding affinity score was selected for reporting for each compound.
- **Docking exhaustiveness and other run settings:** Not recorded in the available project files.
- **Docking logs:** Not currently available in the organised project files.

Binding-affinity values are reported in kcal/mol. They are computational scoring estimates and should not be interpreted as experimental binding constants or proof of enzyme inhibition.

## 4. PASS biological activity prediction

- **Tool:** PASS Online.
- **Input:** Canonical SMILES strings obtained from PubChem.
- **Output recorded:** Predicted activities and Pa (probability of activity) values.
- **Interpretation used in the study:** Pa values greater than 0.7 were treated as predictions of particular interest.
- **Note:** PASS outputs are predictions and do not demonstrate experimentally measured biological activity.

## 5. Protein–ligand interaction analysis

- **Software:** BIOVIA Discovery Studio Visualizer.
- **Analysis:** Two-dimensional interaction diagrams and three-dimensional views were used to inspect predicted ligand–protein contacts.
- **Recorded interaction information:** Key interacting amino-acid residues and major interaction classes, including hydrogen bonds and hydrophobic/aromatic interactions where reported.
- **Interaction distances:** Not included in the saved summary table for all compounds; missing distances have not been inferred.

## 6. ADME prediction

- **Tool:** SwissADME.
- **Purpose:** In silico assessment of physicochemical and pharmacokinetic properties.
- **Recorded output:** The SwissADME results table retained in `results/SwissADME/`.
- **Note:** These are computational predictions, not experimental pharmacokinetic measurements.

## 7. Toxicity prediction

- **Tool:** ProTox-II.
- **Purpose:** In silico toxicity prediction.
- **Recorded output:** The toxicity prediction summary table retained in `results/ProTox-II/`.
- **Note:** The original downloadable ProTox-II report or screenshots were not retained. The repository contains the saved summary table rather than the original prediction report.

## 8. Software and resources

- PyMOL 3.1.8
- PyRx 0.8
- Open Babel
- AutoDock Vina
- BIOVIA Discovery Studio Visualizer
- PASS Online
- SwissADME
- ProTox-II
- PubChem
- RCSB Protein Data Bank (PDB ID: 1HW9)

## 9. Reproducibility notes and unavailable settings

The repository preserves the available protein structures, docked ligand coordinate files, result tables, and interaction figures. Some original run logs and detailed settings were not retained. In particular, the exact ligand-minimisation settings, docking exhaustiveness, and other detailed AutoDock Vina run parameters are not currently documented. These values have deliberately not been reconstructed or guessed.

To reproduce the calculations exactly, the missing settings and original input/output files would need to be recovered or the calculations rerun with fully documented parameters.

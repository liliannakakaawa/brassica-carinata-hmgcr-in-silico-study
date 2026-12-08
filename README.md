# In silico evaluation of *Brassica carinata* microgreen phytochemicals against HMG-CoA reductase

## Project overview
This repository documents an in silico investigation of selected phytochemicals from the GC–MS profile of *Brassica carinata* microgreens, evaluated against human HMG-CoA reductase (PDB ID: **1HW9**). Atorvastatin was included as a reference compound.

The workflow included ligand preparation, PASS Online activity prediction, molecular docking using AutoDock Vina through PyRx, protein–ligand interaction analysis using BIOVIA Discovery Studio Visualizer, SwissADME prediction, and ProTox-II toxicity prediction.

**Interpretation:** These are computational predictions, not experimental evidence of enzyme inhibition, therapeutic efficacy, or safety. Experimental validation is required.

## Reported docking results
Plant-derived compounds had reported binding affinities ranging from **−4.6 to −6.8 kcal/mol**. Atorvastatin had a reported score of **−8.7 kcal/mol**. Vitamin E had the most negative reported score among the plant-derived compounds (**−6.8 kcal/mol**).

The manuscript identifies vitamin E, α-linolenic acid, linoleic acid, and phytol as candidates for further experimental investigation.

## Workflow
1. Selection of compounds from the *B. carinata* microgreen GC–MS profile.
2. Retrieval of ligand structures from PubChem and preparation using PyRx/Open Babel.
3. Preparation of human HMG-CoA reductase structure 1HW9.
4. PASS Online biological activity prediction.
5. Molecular docking using AutoDock Vina through PyRx.
6. Protein–ligand interaction analysis in Discovery Studio Visualizer.
7. ADME/drug-likeness prediction using SwissADME.
8. Toxicity prediction using ProTox-II.

## Repository layout
- `data/gcms/` — original GC–MS workbook and source notes
- `data/protein/` — original and prepared protein structures
- `data/ligand_sources/` — ligand source files, if retained
- `structures/docked_ligands/` — docked ligand coordinate files
- `results/docking/` — docking score table and available outputs
- `results/protein_ligand_interactions/` — interaction summary table
- `results/PASS/` — PASS prediction table
- `results/SwissADME/` — SwissADME results table
- `results/ProTox-II/` — ProTox-II toxicity table
- `figures/` — protein structure and 2D/3D interaction images
- `docs/` — methods/parameters record and data manifest

## Software and resources
PyRx 0.8; Open Babel; AutoDock Vina; PyMOL 3.1.8; BIOVIA Discovery Studio Visualizer; PASS Online; SwissADME; ProTox-II; PubChem; RCSB Protein Data Bank (1HW9).

Record software versions and parameters only where confirmed from saved records.

## Reproducibility and data notes
- Preserve the original GC–MS workbook unchanged.
- Keep `1HW9_original.pdb` separate from `HMGCoA_clean.pdb`.
- Preserve original filenames and file formats where possible.
- Some docking logs, PDBQT files, exact run settings, and prediction reports may not have been retained. This repository therefore documents the saved structures and result tables without claiming that every analysis can be rerun exactly.
- Do not infer missing interaction distances, hydrogen-bond counts, PASS Pi values, or omitted predictions.

## Limitations
Docking scores are approximate scoring-function outputs, not experimental binding constants. PASS, SwissADME, and ProTox-II outputs are predictions. The study does not establish HMG-CoA reductase inhibition in vitro or in vivo.

## Citation and sharing
A formal citation will be added when publication details are finalised. Before making this repository public, confirm that all co-authors agree to sharing the data and figures. Do not upload the full unpublished manuscript unless co-authors and the target journal permit it.

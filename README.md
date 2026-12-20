# In-silico Characterization of Human SARM1 Protein

This is my 5th-semester Computational Lab project from Jamia Millia Islamia (supervised by Prof. Md Imtaiyaz Hassan). I wanted to look closely at **SARM1** - an NAD+ hydrolase protein that drives axonal degeneration after nerve injury-using standard sequence, evolutionary, structural, and docking tools.

You can read the full write-up with all screenshots and tables in [`SARM1_In_Silico_Characterization_Report.pdf`](SARM1_In_Silico_Characterization_Report.pdf).

## What I Did
1. **Sequence & Homology Search:** Pulled the human SARM1 sequence from UniProt (`Q6SZW1`, 724 aa) and ran NCBI BLASTp to find related proteins across vertebrates.
2. **Multiple Sequence Alignment (Clustal Omega):** Aligned 8 vertebrate SARM1 sequences (human, rhesus macaque, mouse, rock pigeon, *Xenopus laevis*, Carolina anole, coelacanth, and spotted gar) to see which parts of the protein stayed conserved.
3. **Phylogenetic Tree (MEGA 12):** Built a Maximum Likelihood tree (JTT model, 500 bootstrap replicates) to check evolutionary relationships.
4. **Homology Modelling & Visualization (SWISS-MODEL & PyMOL):** Built a 3D model of the rock pigeon SARM1 TIR domain using the human Cryo-EM structure (`7NAK`, chain A) as a template, then visualized the homo-octamer assembly in PyMOL.
5. **Molecular Docking (InstaDock / QuickVina-W):** Ran blind docking of 7 small molecules from PubChem against the human SARM1 TIR catalytic domain (`7NAG`, 1.72 Å crystal structure).

## Main Findings
* **Strong vertebrate conservation:** Human and rhesus macaque SARM1 are 99.17% identical (718/724 residues, zero gaps), and mouse is 89.11% identical.
* **The catalytic region is the most conserved:** Across all 8 species, 294 out of 774 alignment columns (38.0%) were completely conserved. The catalytic **TIR domain** had the highest conservation at **66.2%** (94/142 residues), and the key catalytic glutamate (**E642**) was 100% conserved in every single species.
* **Reliable 3D model:** The rock pigeon TIR-domain model matched the human template with 87.14% sequence identity, full coverage (142/142 residues), a GMQE of **0.86**, and QMEANDisCo Global of **0.83 ± 0.05**.
* **Docking results:** Out of the 7 compounds tested against human SARM1 (`7NAG`), **Boldine** and **ADP-ribose** had the best predicted binding scores, while **8-Aminoisoquinoline** had the best ligand efficiency:

| Rank | Ligand | PubChem CID | Binding Energy (kcal/mol) | Predicted pKi | Ligand Efficiency |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Boldine | 10154 | -6.4 | 4.69 | 0.2667 |
| 1 | ADP-ribose | 445794 | -6.4 | 4.69 | 0.1778 |
| 3 | NAD+ (natural substrate) | 5893 | -6.3 | 4.62 | 0.1432 |
| 4 | Aminopyrrolidine derivative | 6914642 | -5.6 | 4.11 | 0.2800 |
| 5 | 8-Aminoisoquinoline | 13927912 | -5.4 | 3.96 | 0.4909 |
| 6 | 2H-2,7-Naphthyridin-1-one | 820151 | -4.9 | 3.59 | 0.4455 |
| 7 | 5-Iodoisoquinoline | 11391181 | -4.7 | 3.45 | 0.4273 |

## Notes & Limitations
* This is a computational/in-silico study—docking scores and homology models are predictions and would need molecular dynamics and wet-lab assays to confirm actual inhibition.
* Blind docking was used here, so binding poses aren't guaranteed to sit inside the exact catalytic pocket, and the crystallographic inhibitor (`1QD` in `7NAG`) wasn't included as a re-docking control.

## Tools Used
`UniProt` · `NCBI BLASTp` · `Clustal Omega` · `MEGA 12` · `SWISS-MODEL` · `RCSB PDB` · `PyMOL` · `PubChem` · `InstaDock (QuickVina-W)`
```[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span)[span_16](start_span)[span_16](end_span)

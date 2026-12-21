Protein–Ligand Binding Pocket Topology (TDA on PDB: 1HSG)

An exploratory tutorial and code walkthrough demonstrating how Topological Data Analysis (TDA) — specifically Persistent Homology — can be applied to 3D protein–ligand crystal structures using **Biopython**, **ripser**, **persim**, **RDKit**, and **PyTorch**.

Using HIV-1 Protease complexed with Indinavir (PDB ID: 1HSG) as a case study, the notebook shows how to extract geometric and chemical descriptors from a binding site and prepare them for machine learning and deep learning models.

Contents

protein-topology-tda-1hsg.ipynb — Main Jupyter notebook (runs end-to-end on local Jupyter or Kaggle with Internet enabled).

requirements.txt — Python dependencies.

Pipeline Overview

Binding Pocket Extraction: Downloads 1HSG from RCSB PDB, removes hydrogens and waters, isolates protein heavy atoms within 7.0 Å of the ligand, and computes H0, H1, and H2 persistent homology on the empty pocket.

Element-Specific Persistent Homology (ESPH): Separates the pocket into hydrophobic (C) and polar (N, O) point clouds to pair geometry with chemistry.

Vectorization for ML/DL: Converts persistence diagrams into fixed-size Betti Curves (1D vectors for XGBoost/MLP/1D CNN), Persistence Barcodes, and Persistence Images (2D heatmaps for 2D CNN).

Interactive Protein–Ligand Topology: Builds a bipartite cross-distance matrix (C ↔ C and N/O ↔ N/O) to isolate direct protein–drug contacts.

3D Contact Mapping & H-Bond Roles: Visualizes polar (≤ 3.5 Å) and hydrophobic (≤ 4.0 Å) links in 3D and labels protein N/O atoms as hydrogen-bond Donors, Acceptors, or Both.

Synthetic In-Silico Ablation: Artificially removes the catalytic ASP 25 dyad to illustrate how Wasserstein Distance, Bottleneck Distance, and Persistence Image Difference Maps quantify active-site disruption.

PyTorch Multi-Modal Demo (TopoChemNet): Minimal two-branch architecture fusing 2-channel Persistence Images (2D CNN) with chemistry contact features (MLP).

I used AI to help write and document parts of the code, while I picked what to explore, worked through the math, and checked the scientific assumptions.
Quick Start

pip install -r requirements.txt
jupyter notebook protein-topology-tda-1hsg.ipynb


If running on Kaggle, enable Internet in the notebook settings so Biopython can download 1HSG directly from RCSB PDB.

Notes on Scope

The ASP 25 removal in Section 7 is a synthetic in-silico ablation for demonstration, not an experimentally solved mutant PDB structure.

The TopoChemNet forward pass in Section 8 uses randomly initialized (untrained) weights as a tensor-shape sanity check only. Training a predictive model requires a labeled affinity dataset such as PDBbind.

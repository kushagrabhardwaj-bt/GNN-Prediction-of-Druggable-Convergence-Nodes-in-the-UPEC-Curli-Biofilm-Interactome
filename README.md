# GNN-Prediction-of-Druggable-Convergence-Nodes-in-the-UPEC-Curli-Biofilm-Interactome

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![PyTorch Geometric](https://img.shields.io/badge/PyG-Graph%20Neural%20Networks-orange.svg)](https://pytorch-geometric.readthedocs.io/)
[![Organism](https://img.shields.io/badge/Organism-E.%20coli%20-teal.svg)](https://www.uniprot.org/proteomes/UP000000539)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Overview

Uropathogenic *Escherichia coli* (UPEC) accounts for **80–85% of community-acquired urinary tract infections (UTIs)** and **65–75% of catheter-associated UTIs (CAUTIs)**. Recurrent, antibiotic-refractory disease is driven by biofilm formation on uroepithelial surfaces and indwelling devices—stabilized by curli amyloid fibers (`csg` operon), chaperone-usher fimbrial adhesins (`fim`, `pap`, `foc`), extracellular polysaccharides (cellulose, colanic acid), and eDNA-binding DNABII proteins (`IHF`, `HU`).

Conventional single-metric centrality rankings capture network topology but overlook sequence context, essentiality, and pocket druggability. This repository implements an **anti-virulence network biology and Graph Neural Network (GNN) pipeline** targeting *E. coli* strain **CFT073** (`NCBI TaxID: 199310` | `UniProt Proteome: UP000000539`) to identify **druggable convergence nodes** and critical protein–protein interaction (PPI) interfaces without exerting bactericidal selective pressure.

---

## Project Architecture & Roadmap

```text
[1. Seed Node Curation] ──► [2. STRING v12 PPI Retrieval] ──► [3. Cytoscape Topological Decomposition]
   (KEGG UPEC Biofilm)         (E. coli CFT073, Score ≥ 0.700)      (7 Sub-Networks & Hub Mapping)
                                                                                 │
[5. Structural Validation] ◄── [4. Multimodal GNN Scoring] ◄─────────────────────┘
 (AlphaFold-Multimer & MD)      (Topology + ESM-2 Embeddings)
```

### Current Milestone Status
- [x] **Literature Review & Seed Curation:** Curated UPEC biofilm matrix, phase-variation, and two-component regulatory genes reconciled to *E. coli* CFT073 locus tags and UniProt IDs.
- [x] **PPI Network Generation (STRING v12):** Retrieved high-confidence interactions (`combined_score >= 0.700`, `0` first-shell interactors).
- [x] **Topological Decomposition (Cytoscape):** Resolved the interactome using a Prefuse Force-Directed layout into functional sub-networks and bottleneck hubs (`papC`, `focC`, `csgD`, `yaiC`, `envZ`, `rcsB`).
- [ ] **Feature Engineering & GNN Training (In Progress):** Integrating ESM-2 protein language model embeddings with topological descriptors to score convergence druggability.
- [ ] **Structural Interface Validation (Planned):** Complex modeling via AlphaFold-Multimer and molecular dynamics (MD) simulations for interface-inhibitor design.

---

## Key Network Findings (STRING v12 & Cytoscape)

At a high-confidence interaction cutoff (`combined_score >= 0.700`), the core UPEC CFT073 biofilm network decomposes into **7 distinct topological components** (24 connected proteins and 9 disconnected singletons):

| Cluster / Module | Constituent Nodes | Node Count | Key Hub / Bottleneck | Primary Functional Role in UPEC |
| :--- | :--- | :---: | :--- | :--- |
| **1. Fimbrial Biogenesis Super-Cluster** | `fimA`, `fimG`, `fimH`, `papA`, `papC`, `papD`, `papG`, `focA`, `focC`, `focD`, `focG`, `focH` | 12 | `papC`, `focC` (ushers); `papD`, `focD` (chaperones) | Stage 1 surface docking, urothelial adherence against urinary shear stress, and chaperone-usher assembly. |
| **2. Curli Amyloid & Biofilm Cluster** | `csgA`, `csgB`, `csgC`, `csgD`, `csgE`, `csgF`, `csgG`, `yaiC` | 8 | `csgD` (master regulator); `yaiC` (diguanylate cyclase) | Stage 3 curli amyloid fiber biogenesis and c-di-GMP-mediated cellulose/biofilm matrix maturation. |
| **3. EnvZ/OmpR/CpxR Signaling Triad** | `cpxR`, `envZ`, `ompR` | 3 | `envZ` (histidine kinase bridge) | Osmoregulation, envelope stress sensing, repression of `fliC` motility, and curli modulation. |
| **4. Rcs Phosphorelay Triad** | `rcsA`, `rcsB`, `rcsF` | 3 | `rcsB` (response regulator) | Outer-membrane stress sensing and transcriptional activation of colanic acid synthesis (`wca` operon). |
| **5. Protein Translocation Pair** | `secA`, `secB` | 2 | `secA`–`secB` complex | General Sec-dependent preprotein export across the bacterial inner membrane. |
| **6. Nucleoid Architecture Pairs** | `himA`–`himD` (IHF); `hupA`–`hupB` (HU) | 4 (2 pairs) | IHF & HU heterodimers | DNA bending, eDNA matrix stabilization, and global transcriptional co-regulation. |
| **7. Disconnected Singletons** | `crl`, `fimE`, `papI`, `sfaB`, `upaG`, `yaiB`, `yceP`, `ygaG`, `yhjT` | 9 | None (below `0.700` cutoff) | Accessory phase-variation regulators, autotransporters, and orphan proteins at high threshold. |

---



## Repository Structure

- `data/raw/cft073_seed_nodes.csv` — Curated UPEC biofilm seed proteins mapped to functional modules.
- `src/fetch_string_ppi.py` — Reproducible REST API client for STRING v12 (`TaxID: 199310`, `required_score=700`, `add_nodes=0`) generating Cytoscape-ready `.tsv` edge lists.
- `src/network_analysis.py` — NetworkX topological decomposition script computing degree, betweenness, closeness, eigenvector centrality, and connected components.
- `src/gnn_convergence_model.py` — PyTorch Geometric Graph Attention / Graph Convolutional architecture fusing structural topology with ESM-2 sequence embeddings.

---

## Author & Academic Affiliation

- **Author:** Kushagra Bhardwaj (`2023451987`) — B.Tech Biotechnology, Sharda School of Bioscience and Technology, Sharda University, Greater Noida  
- **Supervisor:** Dr. Sunita Sharma, Assistant Professor, Department of Biotechnology, Sharda University  
- **GitHub:** [@kush021104](https://github.com/kushagrabhardwaj-bt)

---
project: "Computational Biology & Bioinformatics"
projectMembers:
  - chandulaj@eng.pdn.ac.lk
  - e19249@eng.pdn.ac.lk
  - e19408@eng.pdn.ac.lk
supervisors: []
researchArea: Generative AI
researchPillars: []
coverImage: ./cover_images/Computational_Biology.jpg
---

**Single-cell RNA sequencing** (scRNA-seq) measures gene expression in thousands of individual cells, revealing cell types, cell states and how they change in development and disease. This project develops generative and dynamical models that make such data more complete and more informative. It began with gene expression imputation and now has two lines of work.

## Gene expression imputation with discrete diffusion

Single-cell data are extremely sparse: only a small fraction of each cell's RNA is captured, so many genes that are actually expressed are recorded as zero. These **dropouts** blur the biological signal and weaken downstream analyses such as clustering, cell-type annotation and differential expression.

We recover each cell's likely expression profile from the genes that were observed using **discrete diffusion**. Because expression measurements are counts, the model learns to reverse a gradual corruption process defined directly on discrete values, rather than on continuous Gaussian noise, and restores missing entries step by step. The aim is imputation that fills the gaps while preserving the gene–gene relationships and cell-type structure that make the data biologically meaningful.

We are now extending this approach to **spatial transcriptomics**, which measures gene expression while keeping each measurement's position in the tissue. These data suffer from the same sparsity, and the spatial layout adds information that imputation can draw on.

## Developmental trajectories with neural ODEs and INRs

As cells develop, they move continuously from one state to another, but sequencing destroys the cell it measures. Each cell is therefore seen only once, and an experiment yields snapshots of a population rather than the path any single cell took.

A newly started sub-project infers these **developmental trajectories** from snapshot data. It combines **neural ordinary differential equations** (neural ODEs), which learn the continuous-time dynamics that carry cells from one state to the next, with **implicit neural representations** (INRs), which represent data as continuous functions of their coordinates.

The project draws on MARC's wider research on [diffusion models](/projects/diffusion/) and [implicit neural representations](/projects/inr/).

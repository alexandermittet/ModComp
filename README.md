# Gaussian Tree Models of Gene Length Evolution

Three parts, with the limits stated next to the results. Exam project for *Models for Complex Systems*, University of Copenhagen, spring 2023, by a group of four: Magnus Ejegod, Jonathan Wenshøj, Elias Rønnow and Alexander Mittet. Report dated 31 March 2023 (`AM_ModComp_Gauss.pdf`, 15 pages).

The task: a vertebrate phylogenetic tree of 204 species, with gene length observed in each present-day species. Model how it evolved along the tree and infer the unobserved ancestors. Each node is a Gaussian whose mean depends linearly on its parent and on the branch length (age). Everything is implemented from scratch, because the course rules forbid graphical-model libraries: only NumPy, SciPy, scikit-learn, matplotlib and pandas.

## Part 1: generative model

Forward simulation by breadth-first traversal of the tree.

![Simulated gene lengths](figures/hist_gene_len.png)

## Part 2: inference

Conditional distributions of the hidden ancestors given the observed leaves, computed two ways: via the joint Gaussian (mean and covariance, conditioning with matrix algebra) and via Gaussian belief propagation in canonical form. Checked on simulated data with known ground truth, then applied to the real gene lengths.

![Gene length over ancestors](figures/scat_gene_len_over_ancestors.png)

## Part 3: parameter learning

Linear regression of the model parameters from simulated data:

| Parameter | R^2 on test data |
|---|---|
| alpha | 0.997 |
| beta | 0.9998 |
| sigma^2 (variance) | about -0.06, no better than predicting the mean, as the report states |

![Linear regression coefficients](figures/pt1_coefficients.png)

A hard-assignment EM algorithm for learning from the leaves only is described in the report. We did not get a functional EM implementation.

## Run it

Exam work, not packaged, no requirements file.

```bash
pip install numpy scipy scikit-learn pandas matplotlib jupyter
jupyter notebook "mainMagnus_er nu main.ipynb"   # most complete notebook
```

```
AM_ModComp_Gauss.pdf   Project_Gauss.pdf (assignment)   data/ (tree.csv, vert_genes.csv)   figures/
mainMagnus_er nu main.ipynb   alex_part2.ipynb   magnus2.ipynb, magnus3.ipynb
```

`data/tree.csv` holds parent, child, branch age and species. `data/vert_genes.csv` holds gene length per species and ortholog group. Context: BSc in Machine Learning & Data Science, University of Copenhagen, 2023.

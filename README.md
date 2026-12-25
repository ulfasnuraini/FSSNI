# FSSNI: Fernández–Steel Skew Normal Ising Model for Echocardiographic Segmentation
 
Supplementary material and code for the article
This repository contains the supplementary document of the article, the implementation of the FSSN Ising (FSSNI) model with its two estimation schemes (partially collapsed VIGS and VI-NUTS), the comparison methods, and the scripts and notebook that reproduce every table and figure.
 
---
## Contents
```
FSSNI/
├── FSSN_Ising_Supplementary.pdf   Tables S1–S4, Figs. S1–S4, reproducibility settings
├── FSSNI_clinical_evaluation.ipynb   Clinical evaluation (Table IV, Figs. 6–7, Tables S2–S4, Figs. S1–S4)
```

## Requirements
 
Python 3.10 or later with
 
```
numpy  scipy  scikit-learn  scikit-image  matplotlib  pandas  joblib  jupyter
```
 
```bash
pip install numpy scipy scikit-learn scikit-image matplotlib pandas joblib jupyter
```
 
The results in the article were obtained with Python 3.13, NumPy 2.5, SciPy 1.18, scikit-learn 1.9, scikit-image 0.26 and matplotlib 3.11. Other versions may change the last decimal of some values. No GPU is needed.

**Data availability.** Images A1–A3 are from the public dataset released with Ferreira *et al.*, *Nat. Commun.* 16, 4070 (2025), and must be obtained from that source. The paediatric images P1 and P2 were obtained from Dr. Soetomo General Academic Hospital, Surabaya, Indonesia, and are not publicly available. The notebook can also be run in demonstration mode on simulated images (`DEMO = True`), which checks the installation but must not be used for reporting.
 

# Oral PBPK Model
**Gavage, Drinking Water & Plasma Protein Binding**

## Overview
A multi-route oral PBPK model implemented in Python and R, covering single
bolus gavage, continuous drinking water exposure, and plasma protein binding
sensitivity analysis. Built following FDA PBPK Modeling Workshop (2024,
Dr. Raymond S.H. Yang, Lectures 7–10).

## Model Features
- Gut compartment with first-order absorption (gavage) and zero-order
  input (drinking water)
- First-pass hepatic metabolism (Michaelis-Menten)
- Plasma protein binding — fu sensitivity analysis (fu = 0.05, 0.30, 1.00)
- Route comparison: IV bolus vs gavage vs continuous drinking water
- Steady-state prediction for chronic drinking water exposure
- 7-panel matplotlib figure + interactive Plotly dashboard

## Key Findings
- Highly bound drug (fu=0.05) shows 20× lower free Cmax vs unbound
- Gavage produces peak-trough fluctuation; drinking water gives smooth Css
- First-pass metabolism significantly reduces oral bioavailability
- Route ranking for peak free drug: IV > gavage > drinking water

## Files
- `oral_pbpk_model.ipynb` — Python implementation
- `oral_pbpk_model.Rmd` — R Markdown implementation

## Results
![Oral PBPK](oral_pbpk_model.png)

## Tools
Python · numpy · scipy · pandas · matplotlib · plotly  
R · deSolve · ggplot2 · plotly · patchwork

## Regulatory Relevance
- Drinking water route supports EPA environmental risk assessment scenarios
- Protein binding analysis required for FDA PBPK regulatory submissions
- First-pass modeling supports oral bioavailability predictions in NDA/ANDA

## Training Reference
FDA PBPK Modeling Workshop (2024)  
Dr. Raymond S.H. Yang, Professor Emeritus, Colorado State University  
Lectures 7–10: Oral PBPK Models (Gavage, Drinking Water, Protein Binding)

## Author
Nadia Tasnim Ahmed, PhD  
Pharmaceutical Data Scientist | LC-MS · PBPK · CMC  
github.com/ahmedn12


# Animal Flock Intelligence
### Understanding Collective Behaviour Through Data Science

## 1. Project Overview

Animal Flock Intelligence is a data science and computational research project investigating how simple interactions between individual animals produce complex, coordinated group behaviour.

The project explores collective motion, social interactions, behavioural patterns, and emergent intelligence using animal movement data, statistical analysis, machine learning, network science, and computational simulation.

The central idea is to understand how animals coordinate their movement without requiring a central controller or leader.

## 2. Research Problem

How do individual animals influence one another to produce coordinated collective movement?

We investigate how local interactions such as alignment, attraction, and separation contribute to group-level behaviour.

## 3. Research Objectives

- Analyse individual animal movement trajectories.
- Quantify velocity, acceleration, and directional changes.
- Investigate spatial relationships between neighbouring animals.
- Study collective movement and directional synchronisation.
- Examine how behavioural information propagates through groups.
- Identify behavioural patterns using unsupervised machine learning.
- Construct interaction networks.
- Develop an agent-based flocking simulation.
- Compare simulated behaviour with observed animal movement.

## 4. Primary Research Dataset

The initial research dataset is:

**Social conformity and propagation of information in collective U-turns of fish schools (2018).**

Species: Rummy-nose tetra (*Hemigrammus rhodostomus*).

Dataset repository: Dryad.

Dataset DOI: https://doi.org/10.5061/dryad.9m6d2

The dataset contains individual trajectories from experiments involving different group sizes.

The research investigates collective U-turns, directional information propagation, and social conformity.

## 5. Planned Analytical Methodology

### Data Engineering
- Data acquisition
- Data inspection
- Data cleaning
- Data transformation
- Exploratory data analysis

### Statistical Analysis
- Velocity and acceleration
- Movement direction
- Inter-individual distances
- Group cohesion
- Directional alignment
- Temporal movement patterns

### Machine Learning
- K-Means clustering
- Principal Component Analysis (PCA)
- Behavioural pattern exploration

### Network Science
- Neighbour identification
- Interaction networks
- Network connectivity
- Information propagation analysis

### Computational Modelling
- Boids flocking algorithm
- Separation
- Alignment
- Cohesion
- Parameter experimentation
- Simulation evaluation

## 6. Technology Stack

| Area | Tools |
|---|---|
| Programming | Python |
| Data manipulation | Pandas, NumPy |
| Statistical analysis | SciPy, Statsmodels |
| Visualisation | Matplotlib, Seaborn, Plotly |
| Machine Learning | Scikit-learn |
| Network Analysis | NetworkX |
| Interactive Dashboard | Streamlit |
| Development | Google Colab |
| Version Control | GitHub |

## 7. Project Roadmap

| Day | Milestone |
|---|---|
| 1 | Data acquisition, inspection and EDA |
| 2 | Movement mathematics and statistical analysis |
| 3 | Machine learning and interaction networks |
| 4 | Agent-based simulation and evaluation |
| 5 | Interactive dashboard, documentation and publication |

## 8. Repository Structure

```text
animal-flock-intelligence/
│
├── README.md
├── requirements.txt
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
├── src/
├── dashboard/
├── reports/
│   └── figures/
├── references/
├── docs/
└── tests/
```

## 9. Research Integrity

- Original observations will be preserved separately from processed data.
- Synthetic observations will be explicitly labelled.
- Every transformation will be documented.
- Research conclusions will be supported by analysis.
- Dataset sources and academic publications will be cited.
- Models will be evaluated rather than assumed to be accurate.

## 10. Project Status

**Current phase:** Project setup and documentation.

**Next milestone:** Acquire and inspect the original animal movement dataset.

---

Developed as an independent data science research and portfolio project.
# animal-flock-intelligence
Data science investigation of collective animal movement and emergent intelligence

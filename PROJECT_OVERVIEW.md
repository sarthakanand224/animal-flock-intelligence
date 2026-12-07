
# Project Overview — Animal Flock Intelligence

## 1. Research Theme

Collective Animal Behaviour and Emergent Intelligence.

## 2. Background

Collective animal movement is observed in bird flocks, fish schools, insect swarms, and other social animal groups.

Individual animals interact with nearby members of their group. These local interactions can produce coordinated movement at the group level.

The resulting behaviour is known as emergent collective behaviour.

This project investigates these mechanisms using computational and data-driven methods.

## 3. Central Research Question

How do local interactions between individual animals generate coordinated collective movement, and how can these interactions be quantified and modelled?

## 4. Supporting Research Questions

1. How does the direction of one individual relate to the directions of its neighbours?
2. How do inter-individual distances change during collective movement?
3. How does group size relate to collective directional changes?
4. How does directional information propagate through a group?
5. Can distinct movement patterns be identified using clustering?
6. Can simple behavioural rules reproduce some observed collective patterns?

## 5. Research Dataset

The initial empirical investigation uses the 2018 Lecheval et al. fish-schooling dataset.

Species: Rummy-nose tetra (*Hemigrammus rhodostomus*).

Experimental context:
Fish were observed swimming in a ring-shaped tank, and their individual trajectories were reconstructed.

The dataset contains:
- Individual trajectories for different group sizes.
- Experimental metadata.
- Individual and collective U-turn information for groups of 20 fish.

The dataset contains 57 tracked experiments according to its metadata description.

## 6. Analytical Framework

### Stage A — Data Understanding

- Identify dataset structure.
- Inspect experimental metadata.
- Identify trajectory variables.
- Establish observation units.
- Check data quality.

### Stage B — Movement Analysis

Calculate:

- Position
- Displacement
- Velocity
- Acceleration
- Heading direction
- Inter-individual distance
- Directional alignment

### Stage C — Collective Behaviour

Investigate:

- Group cohesion
- Directional synchronisation
- Collective U-turns
- Movement transitions
- Relationships between group size and behaviour

### Stage D — Machine Learning

Explore:

- K-Means clustering
- PCA
- Behavioural feature spaces
- Cluster interpretation

Machine learning will be used for exploratory behavioural pattern discovery, not to claim that discovered clusters are automatically biological behaviour categories.

### Stage E — Network Analysis

Represent animals as nodes and their spatial or behavioural relationships as edges.

Investigate:
- Neighbour relationships
- Network connectivity
- Local interactions
- Changes in interaction structure

### Stage F — Agent-Based Simulation

Implement a Boids-inspired model using:

1. Separation: avoid excessive proximity.
2. Alignment: move in a similar direction to neighbours.
3. Cohesion: remain near the group.

Explore how changing these rules affects simulated group movement.

The simulation will be treated as a computational model, not direct evidence of the biological mechanisms operating in the fish experiments.

## 7. Validation and Limitations

- Verify trajectory calculations against sample observations.
- Check whether results depend on sampling intervals.
- Distinguish missing observations from actual movement.
- Avoid treating temporal observations from the same animal as independent experiments.
- Compare simulation outputs with empirical patterns.
- Document assumptions and limitations.

## 8. Expected Deliverables

1. Reproducible data processing pipeline.
2. Exploratory data analysis notebook.
3. Movement mathematics notebook.
4. Machine learning analysis.
5. Interaction network analysis.
6. Agent-based simulation.
7. Interactive analytical dashboard.
8. Final research report.

## 9. Completion Criteria

The project will be considered complete when:
- Data provenance is documented.
- Analytical code is reproducible.
- Main findings have supporting visualisations.
- Simulation assumptions are documented.
- Limitations are acknowledged.
- The dashboard can be executed.
- All project files are organised and documented.

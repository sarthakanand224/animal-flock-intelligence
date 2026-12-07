# Data Quality Report
## Animal Flock Intelligence — Day 1

### 1. Dataset overview

- Source: Dryad, DOI: 10.5061/dryad.9m6d2
- Research paper: Lecheval et al. (2018)
- Dataset subset: Four-fish experiments
- Experiment file examined: First CSV in sorted file order
- Observations: 202,354 frames
- Fish tracked: 4
- Sampling frequency: 50 FPS
- Sampling interval: 0.02 seconds
- Variables: X, Y and H for each fish
- X and Y: millimetres
- H: radians, according to the dataset documentation

### 2. Missing-value assessment

Missing observations were identified in all four fish tracks.

| Variable | Missing values |
|---|---:|
| X1, Y1 | 750 each |
| H1 | 899 |
| X2, Y2 | 890 each |
| H2 | 1,025 |
| X3, Y3 | 915 each |
| H3 | 1,004 |
| X4, Y4 | 445 each |
| H4 | 562 |

Position-coordinate missingness was paired: X and Y were missing together.

Longest observed consecutive missing blocks:
- Fish 1: 94 position frames; 105 heading frames
- Fish 2: 89 position frames; 105 heading frames
- Fish 3: 120 position frames; 121 heading frames
- Fish 4: 183 position frames

At 50 FPS, 183 frames correspond to approximately 3.66 seconds.

No missing observations were automatically interpolated or removed.

### 3. Duplicate-row assessment

- Dataset dimensions: 202,354 rows × 12 original variables.
- One exact duplicate row was identified.
- Duplicate row: index 207, matching index 206.
- The duplicate was flagged in a separate analysis copy.
- The original dataset was preserved.

### 4. Heading-change assessment

Absolute differences between consecutive heading observations were calculated.

| Fish | Valid comparisons | Changes >1 rad | Changes >2 rad | Changes >3 rad |
|---|---:|---:|---:|---:|
| 1 | 201,441 | 4 | 4 | 1 |
| 2 | 201,314 | 6 | 6 | 3 |
| 3 | 201,336 | 2 | 2 | 1 |
| 4 | 201,784 | 9 | 9 | 6 |
| Total | 805,875 | 21 | 21 | 11 |

All 21 changes above 1 radian remained above 1 radian after circular wrapping to [-pi, pi].

This indicates that conventional 2*pi angle wrapping does not explain these large changes.

### 5. Possible 180-degree orientation ambiguity

A second test examined angular changes modulo pi.

- 17 of the 21 observations had absolute modulo-pi changes below 0.3 radians.
- Four observations had absolute modulo-pi changes above 0.5 radians.

This pattern is consistent with possible 180-degree orientation ambiguity.

It does not prove tracking errors or establish whether the heading represents a directed orientation or an undirected body axis.

### 6. Heading versus movement direction

Movement direction was estimated from consecutive X and Y coordinates using atan2(dY, dX).

Several large heading changes occurred without comparably large changes in movement direction.

Fish 4 around frames 102013–102019 was investigated in detail:
- Heading exhibited repeated large changes.
- Position coordinates followed a relatively continuous trajectory.
- Movement direction remained comparatively stable.

This is a candidate orientation-tracking discontinuity, not a confirmed error.

Movement direction is not necessarily identical to body heading. Fish may move sideways or backwards relative to their body orientation.

### 7. Additional positional observations

Repeated consecutive displacement values were observed in some frames, including:
- Fish 4: frames 102011–102012.
- Fish 4: frames 102021–102024.

These observations warrant further investigation. Their cause has not been established.

### 8. Data-handling decisions

1. Original raw observations remain unchanged.
2. Missing values have not been automatically filled.
3. Duplicate observations have been flagged, not deleted.
4. Heading values have not been unwrapped or corrected.
5. No observations have been removed based solely on heading-change thresholds.
6. Potential orientation anomalies remain flagged for further investigation.

### 9. Limitations and next steps

Before applying heading corrections, establish the exact meaning and convention of H in the original tracking methodology.

Further work:
- Examine the remaining nine four-fish experiments.
- Investigate heading behaviour across different group sizes.
- Verify the heading definition against the original study and tracking methodology.
- Compare individual trajectories and heading patterns.
- Develop a documented, reproducible preprocessing pipeline.

### 10. Conclusion

The first examined four-fish experiment contains missing observations, one exact duplicate row, and 21 large consecutive-frame heading changes.

Several heading changes are consistent with possible 180-degree orientation ambiguity. However, the available evidence is insufficient to classify them conclusively as tracking errors.

The dataset is retained without destructive modifications.
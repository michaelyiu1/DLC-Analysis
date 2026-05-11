# Joint Trajectory Evaluation Script

This script evaluates the stability of DeepLabCut model predictions by analyzing the relative movement of each joint between consecutive video frames.

---

## Requirements

Install dependencies with:

```bash
pip install pandas matplotlib numpy
```

---

## Input

The script expects a DeepLabCut output CSV file with multi-level column headers (scorer, body part, coordinate).

Update the filename at the top of the script to match your file:

```python
filename = 'Rhea_1_HrnetW32.csv'
```

The CSV should contain predicted x, y coordinates for the following 20 body parts:

`head, neck, left-shoulder, left-elbow, left-wrist, left-fingers, left-hip, left-knee, left-ankle, left-heel, left-toes, right-shoulder, right-elbow, right-wrist, right-fingers, right-hip, right-knee, right-ankle, right-heel, right-toes`

---

## Output

For each of the 20 joints the script produces two plots:

**1. Scatter Plot** — shows all predicted (x, y) positions for the joint across every frame, giving a visual sense of the joint's movement path and any outlier predictions.

**2. Histogram — % Change Between Frames** — shows the distribution of relative joint movement between consecutive frames. The red dashed line marks the 10% threshold. Predictions that exceed this threshold are considered unstable and counted as out-of-bounds occurrences, displayed in the summary box on each plot.

---

## Evaluation Metric

For three consecutive frames A, B, C the relative movement is calculated as:

```
Distance AB = sqrt((xB - xA)^2 + (yB - yA)^2)
Distance BC = sqrt((xC - xB)^2 + (yC - yB)^2)
% Change   = |Distance BC - Distance AB| / Distance AB
```

A % change greater than **10% (0.1)** between consecutive frames is flagged as an unstable prediction. The total count of out-of-bounds occurrences is shown on each histogram.

---

## Notes

- DeepLabCut uses a coordinate system where (0, 0) is at the **top-left** of the frame and y increases **downward**. This is the inverse of standard biomechanical coordinate systems, so trajectory plots will appear vertically flipped relative to anatomical convention.
- Values greater than 1 (100% change) are excluded from the histogram for readability but are still counted in the out-of-bounds total.
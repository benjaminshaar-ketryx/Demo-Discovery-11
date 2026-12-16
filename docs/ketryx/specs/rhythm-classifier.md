---
itemId: sw-rhythm-classifier
itemType: Software Item Spec
itemFulfills: KXITM1GJTK3VMYB9QKB66K1PWEBZ769, KXITM1G7WPW09329Z5AXF1PMCHNXX1E
Software item type: Function
Safety risk class: Class B
---

# Rhythm classifier

Classifies a window of R-R intervals from the wearable ECG patch as normal rhythm or possible atrial fibrillation (AF). AF shows up as an irregularly irregular rhythm, so the classifier flags a possible AF episode when R-R variability stays above a fixed threshold.

Implemented in `src/monitor/rhythmClassifier.js` (`classify`).

## Item fields

### Inputs

- A window of R-R intervals in milliseconds, from the patch connection monitor.
- At least 30 beats (`MIN_BEATS`) are needed to classify.

### Outputs

- `NORMAL_RHYTHM` when the coefficient of variation of the R-R intervals is at or below 0.12 (`IRREGULARITY_THRESHOLD`).
- `POSSIBLE_AF` when it is above 0.12. This output drives the AF notification and the rhythm status screen.
- `INSUFFICIENT_DATA` when the window has fewer than 30 beats or is not a list.

### Rationale

A coefficient-of-variation threshold on R-R intervals is a simple, explainable screen for irregular rhythm. Any change to the threshold or the minimum window changes when patients are notified, so it requires a change impact assessment and re-verification of the AF detection test.

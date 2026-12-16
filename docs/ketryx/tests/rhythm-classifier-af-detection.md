---
itemId: tc-rhythm-classifier-af-detection
itemType: Test Case
itemTests: sw-rhythm-classifier, KXITM1GJTK3VMYB9QKB66K1PWEBZ769, KXITM1G7WPW09329Z5AXF1PMCHNXX1E
---

# Verify the rhythm classifier separates AF from normal rhythm

Verifies that the rhythm classifier flags irregularly irregular R-R windows as possible AF, leaves regular windows as normal rhythm, and refuses to classify windows that are too short.

## Item fields

### Steps

1. Call `classify` with 30 R-R intervals of about 800 ms that vary by less than 5% (a regular rhythm).
2. Call `classify` with 30 R-R intervals that alternate irregularly between 500 ms and 1100 ms (an irregularly irregular rhythm).
3. Call `classify` with 20 R-R intervals.
4. Call `classify` with a value that is not a list.

### Expected behavior

1. Returns `NORMAL_RHYTHM`.
2. Returns `POSSIBLE_AF`.
3. Returns `INSUFFICIENT_DATA`.
4. Returns `INSUFFICIENT_DATA`.

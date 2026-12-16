---
itemId: tc-battery-monitor-thresholds
itemType: Test Case
itemTests: sw-battery-monitor, KXITM5SCTA4J0CH812BZAWSAGCB11ZX
---

# Verify the battery monitor warns once at 15% and once at 5%

Verifies that the battery monitor reports each low-battery warning level exactly when it is crossed, and stays quiet between levels.

## Item fields

### Steps

1. Call `crossedWarning(16, 15)`.
2. Call `crossedWarning(6, 5)`.
3. Call `crossedWarning(12, 10)`.
4. Call `crossedWarning(15, 14)`.

### Expected behavior

1. Returns `15`.
2. Returns `5`.
3. Returns `null`.
4. Returns `null`, because the 15% warning was already crossed.

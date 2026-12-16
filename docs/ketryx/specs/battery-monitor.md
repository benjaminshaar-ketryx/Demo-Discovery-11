---
itemId: sw-battery-monitor
itemType: Software Item Spec
itemFulfills: KXITM5SCTA4J0CH812BZAWSAGCB11ZX
Software item type: Function
Safety risk class: Class A
---

# Battery monitor

Watches the wearable patch's battery level and reports when a reading crosses a low-battery warning level, so the patient notification service can warn the patient before monitoring stops.

Implemented in `src/monitor/batteryMonitor.js` (`crossedWarning`).

## Item fields

### Inputs

- The previous and current battery readings from the patch, as a percentage.

### Outputs

- The warning level crossed (`15` or `5`) when the battery drops to or below it between two readings.
- `null` when no warning level was crossed.

### Rationale

Two warning levels give the patient time to recharge the patch (15%) and a final warning before it shuts down (5%). Each level fires once, when it is crossed, so the patient isn't warned on every reading.

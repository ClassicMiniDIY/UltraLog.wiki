# Tune Tables

UltraLog 4.0.0 can read the tune that TunerStudio writes into a log, or a tune file you open. The tools that need a table (Histogram, Fuel Correction, Knock Map) then take it from the tune. You do not need to paste it.

![Fuel Correction with the fuel table taken from the tune in the log](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-08-tune-table-fuel-correction.png)

**UltraLog only reads a tune. It never writes one.** Nothing remembers which tune you opened. Closing the log drops it.

---

## Where the tune comes from

1. **The tune in the log.** TunerStudio writes the whole tune into the MLG logs of Speeduino, rusEFI and MegaSquirt ECUs. That is the tune the ECU ran while it logged. When a log has one, its card in **Files** says **Tune in log**.
2. **A tune file.** For a CSV or MSL log, or a newer tune, use **File → Open tune…**, or drop the `.msq` on the window. A dropped `.msq` is never loaded as a log. Dropped together with a log, it is attached to that log.

The tune in the log comes first. An opened `.msq` replaces it.

## What each tool does

- **Histogram**: **From tune** puts the fuel, target or ignition table in the comparison view. An AFR target can also be read as lambda.
- **Fuel Correction**: **From tune** uses the fuel (VE) table as the axes, like a paste. **Copy corrected table** then copies the values only, highest load first, ready for TunerStudio's table editor. **Copy with axes** is beside it. A run on a log whose tune holds a different table gets a warning.
- **Knock Map**: **From tune** puts the map on the ignition table's breakpoints.

## What UltraLog offers

- Tables are found by constant name for Speeduino, rusEFI and MegaSquirt: fuel, target and ignition tables with their RPM and load axes. A table whose name is missing, or whose size does not fit its axes, is left out. No other constant is guessed.
- A table is offered only when the tool bins by the load the ECU uses for it. The tool shows the reason when it refuses. For example, a Speeduino ignition table over TPS is not offered to a tool set to MAP.
- Units in a tune are not trusted. rusEFI writes its target table in AFR at 14.7 whatever its stoich setting says, so UltraLog reads that table with 14.7. An AFR target is offered a second time as lambda.
- The table goes through the same strict checks as a paste (see [[Fuel-Correction]]).
- What TunerStudio's table editor pastes for a values-only copy is not confirmed in TunerStudio yet.

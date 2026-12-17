# Health Report

UltraLog 4.0.0 checks every log when it opens and lists the places that are worth a look. The report is the eighth tool (`Ctrl/Cmd + 8`).

![The Health report with its findings](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-07-health-report.png)

The report shows what is in the log. It does not say what is wrong with the engine.

---

## Steps

1. Open a log. Its card in the **Files** panel says how many things there are to check. Click that line, or press `Ctrl/Cmd + 8`.
2. Each finding shows its channel, its worst value, its limit and its places. Step through the places with the arrows.
3. **Show in the Log Viewer** opens a place with the right channels on the chart. **Mark all** puts a marker on each place.
4. The limits, and the channels that were used, are in **Tool Properties**. A changed limit applies when you release the mouse button.

**Copy as text** gives the report for a forum post. Claude can read it through MCP (`get_health_report`). To turn the checks off, clear **Check logs when they open** in Settings.

---

## What UltraLog looks for

- lean running under load
- high injector duty
- fuel pressure lower than the ECU expects
- knock the ECU counted or took out timing for
- hot coolant
- low or high battery voltage
- trigger and sync errors, also while cranking
- sensors that lost their reading (Haltech logs)
- ECU warning lamps

## Honest limits

- **A check that could not run says why.** The report lists these checks with the reason. "Nothing found" lists only checks that ran.
- **Nothing is compared across a join or a gap.** Checks run per recording. In the Haltech multi-log, 9 coolant jumps are all at joins.
- **Channels are found by name, then by the check's own test.** A cranking log fails the usual RPM test, so the check does not look at values first.
- **Counters count rises only,** with the engine in the state the check is about. Trigger errors at 0 RPM and knock in the 2 seconds before a stop are not findings.
- **Limits are stored in °C, V, %, and degrees** whatever your display units are. They apply to every log.
- Picks of channels are saved per log.

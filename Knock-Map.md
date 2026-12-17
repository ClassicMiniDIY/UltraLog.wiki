# Knock Map

UltraLog 4.0.0 adds a **Knock Map**: knock events over RPM and load. It is the ninth tool (`Ctrl/Cmd + 9`) and the fourth table generator. The shared workflow, inspector and export are in [[Tuning-Table-Generators]].

---

## Steps

1. Open a log and press `Ctrl/Cmd + 9`. UltraLog suggests the knock channels: a knock counter, a retard channel, or both.
2. Check the channels in **Tool Properties**, then click **Run**. Each cell shows the knocks counted, or the worst timing taken out. Add more logs to the same map.
3. Click a cell to step through its events in the chart.

A log from a TunerStudio ECU can put the map on its ignition table's breakpoints with **From tune** (see [[Tune-Tables]]).

---

## How events are counted

- **An event, not a sample.** A rise of the counter is one event. Its value is the rise. A fall is a reset. Without a counter, a run of retard above the threshold is one event, at its peak. With both, the counter decides and the retard gives the worst value in the window after the event.
- **A family of channels is one channel.** Channels with the same name apart from digits, and the same unit, are read together. For MHD logs, `Cyl1 Timing Cor` to `Cyl6 Timing Cor` are one channel: rises are summed and the worst cylinder is used. This is how knock on cylinders 2 to 6 is found.
- **Cells.** **Knocks** sums the events. **Worst retard** takes the maximum. A sum or a maximum has no spread, so the confidence legend and *exclude low* are hidden. The inspector and export say events, not median and confidence.
- **Not while starting or stopping.** Knock while the engine starts or stops is left out. The DynamicEFI example counts 2,502 while it stalls, and all of it is rejected.
- **Per recording.** Nothing is counted across a join or a gap in the log. A log that begins mid-pull keeps its first second.
- **No-reading values** are masked, as in the other table tools.
- Haltech's `Knock Control Bank 1 Long Term Trim` is the learned trim, not the knock the ECU reacts to now. UltraLog does not suggest it as the retard channel.

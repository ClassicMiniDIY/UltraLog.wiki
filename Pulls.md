# Pulls (Virtual Dyno)

UltraLog 4.0.0 adds a **Pulls** tool. It finds the full-throttle pulls in your logs, draws them over RPM and estimates wheel power and torque. It is the seventh tool (`Ctrl/Cmd + 7`).

![Pulls: the pull list, the power curve and a compared channel](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-06-pulls-virtual-dyno.png)

**The power is an estimate.** It comes from the car's weight and how fast the RPM rises. It is best for comparing two runs on the same road. Wind and slope change it. It is not valid for a log from a dyno. The word *estimated* stays on the screen, in exports and in MCP.

---

## Steps

1. Open one or more logs and press `Ctrl/Cmd + 7`, or choose **Pulls** in the tool switcher. Every full-throttle pull of every open log is in the list. Tick up to 8 to draw them on top of each other.
2. In **Tool Properties**, press **New car** and type its weight with driver. The chart then shows estimated wheel power and torque.
3. Enter the drag area (CdA) too. Without it the figure is low at speed.
4. Under **Compare a channel**, pick boost, AFR, timing or any other channel to see it over RPM below the power.

---

## How the numbers are made

- **Gears.** UltraLog measures the gear ratios from the log. It uses one ratio per gear: the median of all steady pulls in that gear. It does not fit a ratio per pull, because power goes with the square of the ratio and two equal runs would differ. If the log has no speed channel, enter the gears or work them out from the gearbox, then choose the gear of each pull.
- **Power comes from RPM and the ratio, not from the speed channel.** Many logs update speed far less often than RPM (2 Hz against 20 Hz in one Haltech dyno session).
- **Late speed.** Speed is late in many logs. UltraLog finds one delay for the log, so low gears do not read too low.
- **Smoothing.** The curve is a quadratic fit over a fixed RPM span, the same for every pull. Dashed parts are points where the window was cut by the end of the pull.
- **No guesses.** There is no car preset and no default drivetrain loss. A speed channel without a unit is not used. A pull with clutch or tyre slip, or one shorter than two fitting windows, is marked and gives no power.

---

## Other features

- Cars are saved in `vehicles.json` and work with every log. The choices for one log (gears, ticks, smoothing) are saved with that log.
- **Show in the Log Viewer** opens a pull in the chart with its statistics. **Mark all** puts a marker on each pull (see [[Find-and-Markers]]).
- Export to PDF, PNG or CSV (see [[User-Guide]], Exporting).
- Claude can list the pulls and read their power curves through MCP (`find_pulls`, `get_pull_curve`).

# Starter Views and Same Scale

An empty chart in UltraLog 4.0.0 offers ready-made views. UltraLog builds each one from the channels your log has.

![The starter views on an empty chart](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-01-starter-view-overview.png)

---

## Starter views

The views are **Overview**, **Fuel**, **Boost**, **Ignition and knock**, **Temperatures and pressures** and **Track**. The same list is in **Tool Properties**, above **Plot layouts**.

1. Open a log. The chart is empty.
2. Click a view. UltraLog fills the chart with stacked plots.

Notes:

- A view lists channel roles, not fixed names. A view is applied as a plot layout, so log B, pairs and channel limits work as for a saved layout (see [[User-Guide]], Plot Layouts).
- For each role UltraLog takes the best name only. If the real channel is missing or does not change, the role stays empty. A weaker name was wrong in real logs, for example a calibration resistance read as lambda.
- Views are not saved. Use **Plot layouts** to keep your own.

---

## Same scale

A plot normally scales each channel to its own range. That can draw a lambda target above the measured lambda when it is really below it. In one Haltech log the order was wrong in 34 percent of the records.

Turn on **Same scale** for a plot to give its channels one range per display unit.

![The Fuel view with Same scale on](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-12-fuel-view-same-scale.png)

- UltraLog converts each point to the display unit first. AFR and lambda meet on one lambda range.
- The shared lambda range is cut to 0.6 to 1.6 lambda, and lines are clamped to the plot.
- **Same scale** works in stacked mode per plot, and in single mode with its own switch. The **Fuel** view turns it on for you.
- Exports use the same ranges as the screen.
- Off, every channel is scaled as before.

From the Health report, **Show in the Log Viewer** puts a value and its target in one plot with **Same scale** on (see [[Health-Report]]).

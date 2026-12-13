# Fuel Correction

UltraLog 3.6 adds a **Fuel Correction** tool. It reads your logs, keeps only the steady-state moments, and suggests how much to change each cell of your fuel (VE) table so that measured lambda lands on target. It sits beside the other table tools in the tool switcher (`⌘6` on macOS, `Ctrl+6` elsewhere) and works like them (see [Tuning Table Generators](Tuning-Table-Generators) for the shared workflow, the inspector and export).

The suggestion is exact for tables whose delivered fuel is proportional to the table value: VE tables (Haltech VE mode, Link, Speeduino, rusEFI) and effective-pulse-width tables with dead time handled separately. It is not exact for a pulse-width table that includes dead time.

![Fuel Correction on a Haltech log: channel roles on the left, suggested correction per cell on the right](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/fuel-correction.png)

---

## What to log

| Role | Needed | Notes |
|------|--------|-------|
| Engine speed | yes | |
| Lambda / AFR | yes | Your wideband. AFR is converted with the wideband's display stoich (14.7 by default, also on E85) |
| Lambda / AFR target | strongly | Without it there is **no correction**, only measured lambda. A fixed target would call every rich boost cell too rich |
| Manifold pressure or throttle | yes | The load axis |
| Closed-loop correction (STFT) | if logged | Folded in, see below |
| Long-term fuel trim | if logged | Folded in |
| Fuel cut, limiter / launch cut, ECU accel enrichment, clutch | recommended | Samples during and just after these are rejected |
| Coolant temperature | recommended | Below 70 °C is rejected |
| Injector duty, fuel pressure, expected fuel pressure | recommended | Used for lean-out protection |

Log at 20 Hz or faster. The more passes through each cell, the better: one long cruise counts as one vote.

---

## Steps

1. Load a log and press `⌘6` / `Ctrl+6`.
2. Check the channel roles in **Tool Properties**.
3. In your ECU software, copy the fuel table **with its axes**, then click **Paste fuel table**. UltraLog bins on the table's own breakpoints.
4. Check the two settings under the table:
   - **Load across the top**: on when your table has RPM down the side.
   - **Load axis unit**: UltraLog shows Haltech manifold pressure as **gauge** kPa. If your table's load axis is absolute kPa, choose *kPa absolute → log kPa gauge*. UltraLog suggests this when it can tell.
5. Click **Run**. Add more logs with **Add current file**.
6. Click **Copy corrected table** and paste it back into the ECU software. Or **Copy correction** for the multipliers alone (1.05 = 5 % more fuel).

Use **Apply** below 100 % to move part of the way and converge over a few drives.

![Suggested correction per cell. Blue means the cell is rich, orange lean. The badge in each corner shows the number of visits and the confidence; ⚠ marks a flagged cell that keeps its table value in the corrected copy](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/fuel-correction-table.png)

### ECU software

- **Haltech NSP**: select the whole fuel table in the table view (corner to corner) and copy. UltraLog shows the log's MAP as gauge kPa; if the table's MAP axis is absolute kPa, set the load axis unit as in step 4.
- **Link PCLink**: select the table including the axis cells and copy.
- **TunerStudio** (Speeduino, rusEFI, MegaSquirt): open the VE table, select all cells with the axes and copy. TunerStudio puts load down the side with the highest row first; UltraLog keeps that order when it writes the table back.

A table that cannot be read exactly (ragged rows, text in a cell, mixed decimal marks, an axis that is not in order) is refused with the reason. UltraLog never reads half a table.

---

## Which samples count

Each sample must pass every gate. The run report shows what was used and why the rest was rejected, for example `22 % of running samples used; rejected: 61 % unsteady, 7 % clutch, 4 % invalid samples, 3 % fuel cut`.

| Rejected as | When |
|-------------|------|
| Sensor not ready | the first 20 s after the engine starts, or lambda that has not changed for 2 s |
| Cold engine | coolant below 70 °C |
| Clutch | clutch pressed |
| Fuel cut / Cut active | during fuel cut and 1 s after; during a limiter or launch cut and 0.5 s after |
| AE active | ECU accel enrichment active and 0.3 s after |
| Gear shift | RPM drops more than 300 in 0.2 s, or rises faster than 3000 rpm/s; 0.3 s after |
| Unsteady | throttle, MAP or target lambda moving fast; 0.3 s after |
| Low PW | pulse width below 15 % of its usual value (the injector's non-linear region) |
| Invalid samples | lambda outside 0.6-1.35, or not updating |
| Too short | a stay in one cell shorter than 0.3 s or 3 lambda updates |

Lambda is read **later** than the other channels, by the transport delay: from your Lambda Delay table when you have made one in the same session (Medium or High cells), else about 750 ms × 1000 rpm / RPM, between 80 and 600 ms.

All thresholds are in **Parameters**.

**Formula filter.** Above the fuel table you can add your own condition, with the same editor and presets as the Histogram, for example `"O2 Control State" == 0` to use closed-loop samples only. A sample the formula is false for is counted as **filtered out** in the report. If the formula has an error the run does not start, so you never get an unfiltered table you think is filtered.

---

## ECU trims are folded in

If the ECU was already adding 5 % and the mixture still read 8 % lean, the table is 13.4 % short (1.08 × 1.05). UltraLog multiplies the trims in.

- **Scale**: from the channel unit and the data range: percent (Haltech, rusEFI `Fuel: Trim`), percent of base (Speeduino `Gego`, 100 = no change) or multiplier (1.00 = no change). If the data cannot decide it, the trim is not folded and the report says why. A *total* correction (rusEFI `Fuel: Total correction`) is never folded: it includes temperature corrections that stay applied.
- **Sign**: UltraLog watches which way the trim moves when the engine runs lean or rich, and reports it (`positive adds fuel (the trim follows the lambda error, r = +0.34 over 48352 samples)`). You can set the scale and the sign by hand in **Parameters**.

---

## Confidence and lean-out protection

| Confidence | Rule |
|------------|------|
| Low | fewer than 3 visits, less than 2 s in the cell, or a spread over 3 % |
| Medium | between Low and High |
| High | 6 or more visits, 5 s or more in the cell, and a spread of 1.5 % or less |

A cell marked `⚠` keeps its original value in **Copy corrected table**, whatever the correction says:

- the correction is above 15 % either way (check the wideband, injector data and fuel pressure first),
- it removes fuel where the target is richer than 0.90 λ,
- injector duty went above 85 % (more table value cannot add fuel),
- fuel pressure was more than 5 % below expected.

Click the cell to see the reason. Tick **Include flagged cells** only after you have checked it. Low-confidence and empty cells always keep their value.

UltraLog never clamps a suggestion: it shows the real number and keeps the cell instead.

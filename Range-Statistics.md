# Range Statistics and Frequency View

UltraLog 4.0.0 can work out numbers for one part of a log. Select a range on the chart. The channel cards then show statistics for that range only. From the same range you can open a frequency view of one channel.

![Range statistics on the channel cards](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-02-range-stats.png)

---

## Range statistics

1. In the Log Viewer, hold **Shift** and drag across a part of the chart. Or press **Range stats** beside the record counter to select everything the chart shows.
2. Each channel card shows **Min**, **Mean**, **Max** and **Change** (last value minus first value) for the range. The arrows jump to the lowest and highest value in the range.
3. Above the cards you can zoom to the range, copy the numbers as a table for a spreadsheet, or clear the range. **Shift** + click on the chart clears it too.

Notes:

- The range works on every plot in stacked mode, and while you compare logs. A compared log is read at its own offset.
- The numbers come from the full log data, not from the points drawn on the chart.
- Min and Max are taken after unit conversion. The mean is taken on the raw values. For fuel economy in mpg this matters: L/100km to mpg is a reciprocal, so Min and Max swap, and the mean of mpg values is not the economy.
- A card shows an en dash when the channel has no finite value in the range.
- Selecting a range does not move the view. Escape does not clear it.
- The range is not saved. It is dropped when you switch the time unit of the file.

---

## Frequency view

The frequency view shows the spectrum of one channel over the selected range. It marks the three largest peaks with frequency and period. Use it to put a number on boost control hunting, idle speed hunting or closed-loop lambda cycling.

![The frequency view of one channel](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-03-frequency-view.png)

1. Select a range with **Shift** + drag. A range is required: the visible range changes with every pan, and the view would need a new calculation each time.
2. Click **Frequency** above the channel cards.
3. Pick the channel in the window. The spectrum and the peaks update.
4. **Copy** puts every bin on the clipboard as tab-separated text.

What the view does:

- It refuses a range that crosses a log restart (a join) or a gap in the data, a range with fewer than 64 or more than 2^18 samples, and a constant channel. A join can step a value with no time gap, and that step spreads energy over the whole spectrum.
- It refuses a range that includes a stretch where the ECU gave no reading and UltraLog filled in the last value.
- Above half the rate at which the channel really updates, the spectrum is greyed. Held values make false peaks there.
- A peak can be an alias. A logger has no anti-alias filter, so the window always says so.
- For a channel in a reciprocal unit (mpg), the view uses the log's own unit.

The frequency view is not part of exports or MCP.

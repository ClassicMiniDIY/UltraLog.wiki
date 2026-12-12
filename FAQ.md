# Frequently Asked Questions

Common questions about UltraLog.

---

## General

### What is UltraLog?

UltraLog is a high-performance, cross-platform desktop application for viewing and analyzing ECU (Engine Control Unit) log files. It's designed for automotive tuners, engineers, and enthusiasts who need to analyze data from performance tuning systems.

### Is UltraLog free?

Yes, UltraLog is free and open source under the AGPL-3.0 license. You can use it for personal or commercial purposes, with the requirement that modifications must be shared under the same license.

### What platforms does UltraLog support?

- Windows 10/11 (x64)
- macOS 10.15+ (Intel and Apple Silicon)
- Linux (most distributions, x64)

### Do I need to install anything else?

No additional software is required. UltraLog is a standalone application. On Linux, you may need to install some system libraries (see [[Installation]]).

---

## ECU Support

### Which ECU systems are supported?

Currently supported:
- **Haltech** - Full support (CSV from NSP)
- **ECUMaster EMU Pro** - Full support (CSV export)
- **RomRaider** - Full support (CSV export)
- **Speeduino / rusEFI** - Full support (MLG binary)
- **AiM** - Full support (XRK/DRK binary)
- **Link ECU** - Full support (LLG binary)
- **Emerald** - Full support (LG1/LG2 binary)
- **MegaSquirt / Honda Tuning Studio** - Full support (CSV from TunerStudio)
- **Woolich Racing Tuned** - Full support (CSV from WRT software — motorcycle ECUs)

Coming soon:
- AEM
- MaxxECU
- MoTeC

### My ECU isn't supported. Can you add it?

Yes! Open an issue on [GitHub](https://github.com/SomethingNew71/UltraLog/issues) with:
- ECU system name and model
- Software version used for logging
- A sample log file (if possible)
- Any documentation links

### Why do I need to export to CSV for some ECUs?

Some ECU software uses proprietary binary formats that aren't publicly documented. CSV export is universally supported and ensures accurate data parsing.

---

## File Handling

### What file types can UltraLog open?

- `.csv` - CSV log files (Haltech, ECUMaster, RomRaider, MegaSquirt, Woolich Racing Tuned)
- `.log` - Standard log files
- `.txt` - Text-based log files
- `.mlg` - MegaLogViewer binary (Speeduino/rusEFI)
- `.xrk`, `.drk` - AiM binary format
- `.llg` - Link ECU binary format
- `.lg1`, `.lg2` - Emerald ECU binary format (both files required)

### How do I know which format my file is?

UltraLog automatically detects the format based on file contents, not the file extension. Just load the file and UltraLog will identify it.

### How large of files can UltraLog handle?

UltraLog uses LTTB downsampling to handle very large files efficiently:
- Files up to 50MB load in seconds
- Files 100MB+ may take longer but are fully supported
- Memory usage is approximately 1-2× file size

### Can I open multiple files at once?

Yes! Each file opens in its own tab. You can switch between tabs and each maintains its own channel selections.

### Can I overlay two logs to compare them?

Yes. In the Channels panel, choose the second log under **Compare** (or **File → Compare with…**). Channels pair by name, the second log is dashed in the same color on a shared scale, and **Log B offset** or **Align at cursor** lines the two logs up. See [Comparing Two Logs](User-Guide#comparing-two-logs).

### Why can't I load the same file twice?

This is intentional to prevent confusion. If you need to reload a file:
1. Close the existing tab
2. Load the file again

---

## Data Display

### Why are all channels shown on a 0-1 scale?

UltraLog normalizes all channels to a 0-1 range so you can compare data with vastly different scales on the same chart. For example, RPM (0-8000) and AFR (10-18) can be visually compared.

The actual values with proper units are always shown in the legend.

### How many channels can I display at once?

Up to 10 channels can be displayed simultaneously. This limit ensures the chart remains readable and maintains performance. While you compare two logs, a pair (the same channel from both logs) counts as one.

### Why do some channel names look different than in my ECU software?

If Field Normalization is enabled (View → Field Normalization), channel names are standardized for consistency. Disable this to see original ECU names.

### What do the Min/Max values in the legend mean?

- **Min** - The lowest value for that channel across the entire log
- **Max** - The highest value for that channel across the entire log

These help you understand the range of data at a glance.

### How do I see the exact value at a specific time?

- Move the mouse over the chart: a box next to the pointer shows every channel's value at that point
- Or click on the chart at the desired time: the legend shows the value at the cursor position
- For precise timing, type the time in seconds in the timeline input

---

## Units

### How do I change units?

1. Click the **Settings** icon (⚙️) in the activity bar
2. Scroll to the **Units** section
3. Select your preferred units for each category (Temperature, Pressure, Speed, etc.)

### Does changing units modify my data?

No. Unit conversion is display-only. Your original data is never modified. You can switch between units freely without affecting the underlying data.

### Why does my temperature show 363 instead of 90°C?

Some ECUs (like Haltech) store temperature in Kelvin. Check your unit preference in the Settings panel → Units → Temperature. If set to Kelvin, you'll see 363K. Change to Celsius to see 90°C.

---

## Playback

### What playback speeds are available?

- 0.25x (quarter speed)
- 0.5x (half speed)
- 1.0x (real-time)
- 2.0x (double speed)
- 4.0x (4x speed)
- 8.0x (8x speed)

### What is Cursor Tracking mode?

When enabled (Settings → Display → Cursor Tracking), the chart automatically scrolls to keep the cursor centered as you scrub through data. This is useful for following data through long logs.

### Can I jump to a specific time?

Yes. Click on the time display in the timeline controls and type the time in seconds.

---

## Export

### What export formats are available?

- **PNG** - 1920×1080 image of the chart or table
- **PDF** - A4 landscape document with real, selectable text
- **CSV** - The selected channels' data as a spreadsheet (Log Viewer only)

Open the Export dialog from **File → Export...**, the **Export...** button in the Tools panel, or `Ctrl/Cmd + E`. Choose the format and a theme: **Paper** (light, the default, prints cleanly) or **Graphite** (dark, ink-saving grey). UltraLog remembers your choice, with a separate theme per format. Every export is the same sheet: the UltraLog lockup, a title, the time range with record and channel counts, the chart or table, a legend or color scale, and a footer with ultralog.co, the version and the export date.

Exports always use the color blind safe palette, so anyone you share them with can read them.

### What does each tool export?

- **Log Viewer** - The visible time range of the chart
- **Scatter Plots** - Both plots side by side, each colored by hits or by its Z channel
- **Histogram** - The grid as the tool shows it, with custom ranges, sample filters and minimum-hits blanking applied
- **Lambda Delay / Accel Enrichment** - The table with values, count badges and edge labels

### How do I copy the chart into a document?

Click **Copy image** in the Export dialog. It copies just the chart or table, without the header or footer, to the clipboard.

### How do I export the raw data?

In the Log Viewer, open the Export dialog and choose **CSV**. UltraLog writes the channels you have selected, computed channels included, with a `Time (s)` column. Names are as shown in the legend and values are in your display units. Choose **Full log** for every record or **Visible range** for the chart's current zoom. The file opens in Excel, Numbers, LibreOffice and Google Sheets. See [Exporting Data as CSV](User-Guide#exporting-data-as-csv).

### Why is my exported image low resolution?

It should not be. Exports are a fixed 1920×1080 PNG or a vector PDF, whatever the window size. If text looks small in a PNG, use the PDF, which scales without loss.

---

## Tools and Analysis

### What analysis tools are available?

UltraLog v2.0 includes several built-in analysis tools accessible from the Tools panel:

- **Scatter Plot** - XY correlation between two channels, colored by hit count or by the mean, min or max of a third channel (e.g. AFR over RPM × MAP)
- **Histogram** - 2D heatmap visualization with configurable grid sizes
- **Analysis Tools** - Four categories:
  - **Filters** - Moving average, Kalman filter, signal processing
  - **Statistics** - Min/max, percentiles, standard deviation
  - **AFR** - Air-Fuel Ratio analysis with target comparison
  - **Derived** - Calculate new channels from existing data

### How do I use the histogram tool?

1. Click the **Tools** icon (🔧) in the activity bar
2. Select **"Histogram"** from the tool selector
3. Choose X-axis and Y-axis channels
4. Optionally select a Z-axis channel for color coding
5. Select grid size (10x10, 16x16, 20x20, or 25x25)
6. Toggle between "Hit Count" and "Average Z-Value" modes

The histogram shows a 2D heatmap using the theme's color map (cividis-style, low to high). Empty cells are hatched, so "no samples" never looks like a low value.

### How do I run an analysis?

1. Click the **Tools** icon (🔧) in the activity bar
2. Select **"Analysis"** from the tool selector
3. Choose a category (Filters, Statistics, AFR, or Derived)
4. Select a specific analysis tool
5. Configure parameters as needed
6. Click **"Run Analysis"**
7. Optionally save results as a computed channel

### Can I save analysis results?

Yes! After running an analysis, you can click **"Save as Computed Channel"** to add the results to your channel list for visualization alongside your original data.

---

## Performance

### Why is UltraLog so fast with large files?

UltraLog uses the LTTB (Largest Triangle Three Buckets) algorithm to reduce millions of data points to a maximum of 2,000 for display. This preserves visual accuracy while ensuring smooth rendering.

### How can I improve performance?

1. Use the release build (not debug)
2. Close tabs for files you're not using
3. Select only the channels you need
4. Ensure adequate system memory (8GB+ recommended)

### Does UltraLog use GPU acceleration?

UltraLog uses OpenGL (via glow) for rendering, which provides hardware acceleration on most systems.

---

## Accessibility

### Is there a color blind mode?

Yes! Enable **Settings → Display → Color blind mode**. It switches to color blind safe data colors (Okabe-Ito, 8 colors), the cividis sequential map and a blue/orange diverging map for heatmaps, dashed and labelled lines, stronger text contrast, and a white cursor.

### Is there a high contrast mode?

Yes. Enable **Settings → Display → High contrast** for black grounds, white text and outlined controls. It turns the neon effects off and locks the Ultra intensity slider.

### What is Ultra intensity?

The theme menu at the end of the menu bar (or **Settings → Display → Ultra intensity**) sets how much neon the interface wears, from 0 to 100. The named stops are Stealth (0, the default), Night Drive (35), Neon (70) and Ultra (100). Higher values add glow, gradients and a grid floor under the chart. It never changes your data colors or text contrast.

### What happens when I select more channels than the palette has colors?

Later series repeat the palette colors dashed, then dotted, so every line stays distinct.

### Can I change the font size?

Yes! UltraLog v2.0 includes font scaling. Go to **Settings → Display → Font Size** and choose from S (Small), M (Medium), L (Large), or XL (Extra Large).

---

## Technical

### What is UltraLog written in?

UltraLog is written in Rust using the egui/eframe GUI framework.

### Is UltraLog open source?

Yes, UltraLog is open source under the AGPL-3.0 license. The source code is available at [GitHub](https://github.com/SomethingNew71/UltraLog).

### Can I contribute to UltraLog?

Yes! Contributions are welcome. See [[Development]] for information on building from source and contributing.

### Does UltraLog send any data to the internet?

UltraLog sends **anonymous usage analytics** to help improve the application. This includes:

- App version and platform (Windows/macOS/Linux)
- ECU type when loading files (e.g., "Haltech")
- Feature usage (exports, tool switches, playback)
- For a file that fails to load: its extension, its size, and the first 8 bytes of a binary file (never its name, path or contents)

**What is NOT sent:**

- Your log file data or contents
- File names or paths
- Any personal information
- Channel names or values

All analytics are anonymous with no persistent identifiers. See [[Privacy]] for complete details.

### Where does UltraLog store settings?

Your settings persist across sessions. UltraLog saves these automatically and restores them on the next start:

- **Unit preferences**
- **Display settings** - Font size, grid, cursor tracking and other display options
- **Theme** - Ultra intensity, Color blind mode and High contrast
- **Field normalization** - The on/off setting and your custom mappings
- **Export choices** - The last format, the theme for each format, and the CSV range
- **Computed channel library** - Saved separately to:
  - Linux: `~/.config/ultralog/computed_channels.json`
  - macOS: `~/Library/Application Support/UltraLog/computed_channels.json`
  - Windows: `%APPDATA%\UltraLog\computed_channels.json`

---

## Troubleshooting

### Where can I get help?

1. Check the [[Troubleshooting]] page
2. Search [GitHub Issues](https://github.com/SomethingNew71/UltraLog/issues)
3. Open a new issue if needed

### How do I report a bug?

Open an issue on [GitHub](https://github.com/SomethingNew71/UltraLog/issues) with:
- UltraLog version
- Operating system
- Steps to reproduce
- Sample file if applicable

### How do I request a feature?

Open an issue on [GitHub](https://github.com/SomethingNew71/UltraLog/issues) and describe:
- What feature you'd like
- Your use case
- Any examples or references

---

## Version and Updates

### What version am I running?

Check **Help → About UltraLog** for the version, the license, project links and a **Check for Updates** button.

### How do I update UltraLog?

1. Download the latest release from [GitHub Releases](https://github.com/SomethingNew71/UltraLog/releases)
2. Replace the old binary with the new one
3. On macOS/Linux, you may need to re-apply execute permissions

### Does UltraLog auto-update?

No. Updates are manual downloads from GitHub Releases. This ensures you control when updates are applied.

---

## Still Have Questions?

If your question isn't answered here:

1. Check the [[User-Guide]] for detailed feature documentation
2. See [[Troubleshooting]] for common issues
3. Open a GitHub Issue for support

---

## Next Steps

- [[Getting-Started]] - Quick introduction
- [[User-Guide]] - Complete feature reference
- [[Troubleshooting]] - Common issues and solutions

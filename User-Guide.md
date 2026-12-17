# User Guide

This comprehensive guide covers all features and functionality of UltraLog. It is current for version 4.0.0.

## Table of Contents

- [Interface Overview](#interface-overview)
- [Loading Files](#loading-files)
- [Channel Selection](#channel-selection)
- [Chart Interaction](#chart-interaction)
- [Plot Layouts](#plot-layouts)
- [Comparing Logs](#comparing-logs)
- [Timeline and Playback](#timeline-and-playback)
- [Tools Panel](#tools-panel)
- [Settings Panel](#settings-panel)
- [Computed Channels](#computed-channels)
- [Exporting](#exporting)
- [About Window](#about-window)
- [Accessibility Features](#accessibility-features)
- [Keyboard Shortcuts](#keyboard-shortcuts)

---

## Interface Overview

### Main Window Layout

UltraLog v2.0 features a redesigned VS Code-style interface with an activity bar on the far left side:

```
┌─────────────────────────────────────────────────────────────────┐
│  [Tab 1] [Tab 2] [Tab 3]                            [Tab Bar]   │
├─┬────────┬──────────────────────────────────┬───────────────────┤
│A│        │                                  │                   │
│C│ PANEL  │                                  │                   │
│T│        │                                  │                   │
│I│ FILES  │          CHART AREA              │                   │
│V│   OR   │                                  │                   │
│I│CHANNELS│                                  │                   │
│T│   OR   │                                  │                   │
│Y│ TOOLS  │                                  │                   │
│ │   OR   │                                  │                   │
│B│SETTINGS│                                  │                   │
│A│        │                                  │                   │
│R│        │                                  │                   │
├─┴────────┴──────────────────────────────────┴───────────────────┤
│  [▶] [⏸] [⏹]  [1.0x ▼]  ═══════○═══════════  00:15.234 / 02:30  │
└─────────────────────────────────────────────────────────────────┘
                          [Timeline Controls]
```

### Activity Bar (Left Edge)

The activity bar contains four icons that switch between different panels:

| Icon | Panel | Purpose |
|------|-------|---------|
| 📁 Folder | **Files** | File list, drop zone, loaded files management |
| 📋 List | **Channels** | Channel selection, search, selected channel cards |
| 🔧 Wrench | **Tools** | Scatter plot, histogram, and analysis tools |
| ⚙️ Gear | **Settings** | All application settings |

Click an icon to open that panel. Click it again to close the panel.

### Tab Bar (Top)

- Switch between multiple open log files
- Each tab shows the filename
- Close tabs with the × button
- Each tab maintains its own channel selections and view state

### Chart Area (Center)

- Main data visualization area
- Displays selected channels as time-series graphs
- Shows cursor with current time position
- Legend with channel info and values

### Timeline Controls (Bottom)

- Playback buttons (Play, Pause, Stop)
- Speed selector
- Timeline scrubber
- Time display and manual input

---

## Loading Files

### Supported File Types

| Extension | Format | ECU System |
|-----------|--------|------------|
| `.csv` | CSV text files | Haltech, ECUMaster, RomRaider, MegaSquirt, Woolich Racing Tuned, and other delimited logs (Generic CSV) |
| `.log` | Standard log files | Various |
| `.txt` | Text-based log files | Various |
| `.mlg` | MegaLogViewer binary | Speeduino/rusEFI |
| `.xrk`, `.drk` | AiM binary format | AiM data loggers |
| `.llg` | Link log format | Link ECU |
| `.lg1`, `.lg2` | Emerald binary format | Emerald ECU (both files required) |

### Loading Methods

**Method 1: Activity Bar**

1. Click the **Files** icon (📁) in the activity bar
2. Click the **"Select a file"** button
3. Navigate to your log file
4. Click **Open**

**Method 2: Drag and Drop**

1. Drag one or more files from your file manager
2. Drop them anywhere on the UltraLog window
3. Files load automatically

### Multi-File Support

- Each file opens in its own tab
- Click tabs to switch between files
- Close tabs with the × button
- Duplicate files are automatically detected and rejected

### File Information

After loading, the Files panel shows:

- **File name**
- **ECU type** (Haltech, ECUMaster, Speeduino, AiM, Link, Emerald, MegaSquirt, Woolich, etc.)
- **Channel count**
- **Duration**
- **Delete button** to remove the file

### Time Unit

Some logs do not say whether their time column is in seconds or milliseconds. Generic CSV files, and RomRaider-style files with a bare `Time` header, are examples. When UltraLog has to guess:

- the message after loading names the unit it used,
- the file card shows **Time unit not in file: read as ...** and an **s | ms** switch.

If the log's duration looks wrong by a factor of 1000, click the other unit. The log rescales at once, without a reload. Computed channels that use a time shift (for example `Boost@-0.5s`) are calculated again. When the file is compared with another log, the compare offset is set back to 0.

The choice lasts until the file is closed. When you open the file again, UltraLog guesses again.

---

## Channel Selection

### Accessing the Channels Panel

Click the **Channels** icon (📋) in the activity bar to open the Channels panel.

### Panel Layout

The Channels panel contains:

1. **Search box** - Filter channels by name
2. **Available channels list** - All channels from the loaded file
3. **Selected channel cards** - Currently displayed channels with color indicators

### Selecting Channels

1. Use the search box to filter channels (e.g., type "rpm" or "afr")
2. Click a channel name to add it to the chart
3. The channel appears as a card in the "Selected Channels" section
4. Click the channel card or name again to remove it

**Limit:** Maximum of 10 channels can be displayed simultaneously.

### Channel Cards

Each selected channel shows:

- **Color indicator** - Matches the line on the chart
- **Channel name** - May be normalized if Field Normalization is enabled
- **Current value** - Value at cursor position with units
- **Remove button** (×) - Deselect the channel

### Channel Colors

Channels are assigned colors from the Night Drive data palette. With **Color blind mode** on, they are assigned from an 8-color Okabe-Ito palette that stays distinguishable for the common types of color vision deficiency (see [Color Blind Mode](#color-blind-mode)).

When you select more channels than the palette has colors, later series repeat the colors **dashed**, then **dotted**, so every line stays distinct. Data colors follow Color blind mode only. The Ultra intensity setting never changes them.

While you compare logs, the dash shows the log instead: log A is solid, log B is dashed and log C is dotted, in the same color (see [Comparing Logs](#comparing-logs)).

---

## Chart Interaction

### The Chart Display

The main chart shows:

- **Y-axis:** Normalized values (0-1 scale)
- **X-axis:** Time in seconds
- **Lines:** One colored line per selected channel
- **Cursor:** Vertical line showing current position
- **Legend:** Channel info with min/max/current values

### Normalized Display

All channels are displayed normalized to a 0-1 range:

- **Why?** Allows comparing channels with vastly different scales
- **Example:** RPM (0-8000) and Lambda (0.7-1.3) can be compared visually
- **Original values** are shown in the legend with proper units

### Mouse Controls

| Action | Result |
|--------|--------|
| **Click** | Move cursor to clicked position |
| **Scroll** | Zoom in/out on time axis |
| **Drag** | Pan the view left/right |
| **Double-click** | Reset zoom to fit all data |

### Legend Information

For each selected channel, the legend displays:

```
■ Channel Name    Min: 0.00    Max: 100.00    Current: 45.67 units
```

- **Color indicator** - Matches the line on the chart
- **Channel name** - May be normalized if Field Normalization is enabled
- **Min/Max** - Peak values across the entire log
- **Current** - Value at cursor position with unit symbol

### Values at the Pointer

Move the mouse over the chart and a thin line follows the pointer, with a box listing every channel's value at that point. You do not have to click. The legend keeps the values at the cursor you clicked, so you can compare a fixed point with wherever the mouse is.

- While you compare logs, the box tags each row **A**, **B** or **C**. A dash means that log has no data at that time
- The box moves to the other side of the pointer near the edge of the chart
- It hides while you drag to pan, over the legend, and while Align at cursor waits for its click
- Turn it off in **Settings → Display → Values at the pointer**

---

## Plot Layouts

A plot layout saves the way you set up the Log Viewer, so you do not have to rebuild it for every log. It records:

- single or stacked plot mode
- each plot area, with its name, height and collapsed state
- the channels in each plot

### Saving a Layout

1. Set up the plots and channels you want.
2. Open the **Tool Properties** panel. Under **Plot layouts**, type a name.
3. Click **Save** (or press Enter). A layout with the same name is replaced.

### Applying a Layout

1. Open a log.
2. Under **Plot layouts**, pick the layout and click **Apply**.

**Apply** replaces the channels and plots in the current tab. The message after it says how many channels it added and names the ones the log does not have. The plots still appear when a channel is missing.

### How Channels Are Matched

- Channels are found by name: first the exact name, then the same name in any letter case.
- With **Field Normalization** on, a channel also matches when both names normalize to the same channel, so a layout can work across ECUs (for example `RPM` and `engine/rpm`).
- A computed channel in a layout is added only if that computed channel is already applied to the log.
- While you compare logs, the layout restores log A's channels, and the matching channels of the compared logs come back paired.
- The usual limits apply: 10 plot areas, 10 channels per plot.

### Where Layouts Are Stored

Layouts are saved in `plot_layouts.json` in the UltraLog settings folder:

- macOS: `~/Library/Application Support/UltraLog/`
- Windows: `%APPDATA%\UltraLog\`
- Linux: `~/.config/ultralog/`

Copy the file to move your layouts to another computer. To delete a layout, pick it and click **Delete**.

---

## Comparing Logs

Overlay up to two more logs on the current tab, for example the same pull before and after a tune change, or one pull on two fuel maps. A tab compares up to three logs. The tab's own file is log **A**. The others are log **B** and log **C**.

![Three logs compared in one tab](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-11-compare-three-logs.png)

### Choosing Log B and Log C

1. Load the logs and open the tab of the first one
2. In the Channels panel, choose the second log under **Compare**, or use **File → Compare with…**
3. Repeat to add a third log. The next free letter is used: if you remove B, C stays C and the next log you add is B
4. **Open file…** loads a log that is not open yet and adds it to the tab you asked from

Choose **None** for a log to stop comparing it. Its channels leave the tab. Opening a log over the limit of three shows a message, and the file stays in its own tab.

### Pairs

- When you pick a channel, its match from every compared log is added too, paired by name. With field normalization on, names are matched after normalization, so `Engine Speed` pairs with `RPM`
- A pair has one color. The line shows the log: log A is solid, log B is dashed and log C is dotted
- A pair shares one scale, so the higher peak looks higher. Without this, every channel fills its own 0-1 range and two different pulls would look the same
- The **Log A | Log B | Log C** switch shows the channel list of that log, to add a channel that only that log has
- A card marked **not in B** (or **C**) has no match in that log. Computed channels are not paired
- On a card, **×** removes that channel and the trash button removes the whole pair
- A pair counts as one channel against the 10-channel limit. With two compared logs the limit counts lines, because three lines per pair cost more

### Lining the Logs Up

All logs start at 0 s. To line up two events, use these controls for each compared log:

- **Offset** - seconds added to that log's times. Drag or type a value, or use −1, −0.1, +0.1 and +1 s. **Reset** sets it back to 0
- **Align at cursor** - put the cursor on an event in log A (for example the throttle tip-in), click **Align at cursor** for the log, then click the same event in that log on the chart. The log moves so that point sits under the cursor. Esc cancels

The timeline covers every log, including any part of a compared log before log A starts.

### Reading the Chart

- The legend, the direct labels and the channel cards tag every series **A**, **B** or **C**; hover the tag on a card to see the file name
- Legend values come from each log at the cursor, and stay blank where a log has no data
- Min/Max jumps on a compared log's card land on the right point of the shared timeline
- The GPS track map stays on log A, and its "Color by" lists log A's channels only
- Scatter, Histogram and the table tools read log A. The Health report shows one report per log, in letter order. Markers and the lap reference list cover every compared log

### Exporting a Comparison

The exported sheet strokes each log by its letter, tags the legend `A ·`, `B ·` and `C ·`, and adds one line per log with its file name and offset.

A CSV export has one row per record of log A. Columns of a compared log are tagged `B ·` or `C ·` and hold that log's nearest sample at that time, with the offset applied. A cell is empty where that log has no data.

---

## Timeline and Playback

### Timeline Controls

Located at the bottom of the window:

```
[▶] [⏸] [⏹]  [1.0x ▼]  ═══════○═══════════  00:15.234 / 02:30.000
```

### Playback Buttons

| Button | Action |
|--------|--------|
| ▶ Play | Start/resume playback |
| ⏸ Pause | Pause at current position |
| ⏹ Stop | Stop and reset to beginning |

**Keyboard shortcut:** Press `Space` to Play/Pause

### Playback Speed

Available speeds:

- 0.25x (quarter speed)
- 0.5x (half speed)
- 1.0x (real-time)
- 2.0x (double speed)
- 4.0x (4x speed)
- 8.0x (8x speed)

### Timeline Scrubber

- **Click** anywhere on the timeline to jump to that time
- **Drag** the handle to scrub through the data

### Time Display

Shows `current time / total duration` in seconds

### Manual Time Input

Click on the time display to type a specific time in seconds.

### Cursor Tracking Mode

When enabled (Settings → Display → Cursor Tracking):

- The chart automatically scrolls to keep the cursor centered
- Useful when scrubbing through long logs
- The view window adjusts dynamically

---

## Tools Panel

### Accessing Tools

Click the **Tools** icon (🔧) in the activity bar to open the Tools panel.

### Available Tools

The tool switcher at the top of the main window has nine tools:

1. **Log Viewer** (`Ctrl/Cmd + 1`)
2. **Scatter Plots** (`Ctrl/Cmd + 2`)
3. **Histogram** (`Ctrl/Cmd + 3`)
4. **Lambda Delay** (`Ctrl/Cmd + 4`) — see [Tuning Table Generators](Tuning-Table-Generators)
5. **Accel Enrichment** (`Ctrl/Cmd + 5`) — see [Tuning Table Generators](Tuning-Table-Generators)
6. **Fuel Correction** (`Ctrl/Cmd + 6`) — see [Fuel Correction](Fuel-Correction)
7. **Pulls** (`Ctrl/Cmd + 7`) — see [Pulls](Pulls)
8. **Health** (`Ctrl/Cmd + 8`) — see [Health Report](Health-Report)
9. **Knock Map** (`Ctrl/Cmd + 9`) — see [Knock Map](Knock-Map)

The Log Viewer has more tools of its own in 4.0.0: [Range Statistics and Frequency View](Range-Statistics), [Find by Condition and Markers](Find-and-Markers), [Starter Views and Same Scale](Starter-Views) and [Lap Timing](Lap-Timing). The table tools can read a tune: see [Tune Tables](Tune-Tables).

The Tools panel also opens the **Analysis** window, lists the table generators with their current status, and has an **Export...** button that opens the Export dialog (see [Exporting](#exporting)).

---

### Scatter Plot Tool

The Scatter Plots tool shows two plots side by side, each placing every sample of the log at its X and Y values on a fine 512 × 512 grid. Each cell is colored by how many samples landed in it, or by the value of a third channel there.

**How to use:**

1. Switch to **Scatter Plots** in the tool switcher (`Ctrl/Cmd + 2`)
2. In the **Tool Properties** panel, set the **Left plot** and **Right plot** separately:
   - **X Axis** and **Y Axis** - any channel of the log, including computed channels
   - **Z Axis** - **Hits** (the default) or a channel to color the cells by
3. Hover a cell to read its X, Y, hit count and Z value; click to pin that point. The pinned point is shown under the plot; clear it with **×**

**Coloring by hits:**

With **Z Axis** set to **Hits**, each cell is colored by how many samples fall in it, on a log scale so a cell with a few samples still shows next to one with thousands. Use it to see where the engine spends its time.

**Coloring by a channel:**

Pick a channel for **Z Axis** (for example AFR or lambda over RPM × MAP) and each cell is colored by that channel's samples in the cell. **Cell value** chooses which statistic:

| Cell value | Shows | For AFR / lambda |
|------------|-------|------------------|
| **Mean** | The average of the cell's samples | The typical mixture at that RPM and load |
| **Min** | The lowest sample in the cell | The richest reading |
| **Max** | The highest sample in the cell | The leanest reading |

Unlike the Histogram's **Average Z-Value**, which averages over a coarse grid, the scatter plot keeps 512 cells per axis, so Min and Max show single lean or rich readings instead of hiding them in an average.

- **Auto color range** (on by default) spans the lowest to highest cell value. Turn it off and type a fixed range (for example 0.75 – 1.25 λ or 11 – 16 AFR) to compare both plots, or two logs, on the same scale. A few extreme readings, such as a lean spike on overrun, stretch the automatic range; a fixed range keeps the colors useful.
- Values on both sides of zero (a lambda-error computed channel, a correction %) use the **diverging** color map centered on zero; everything else uses the **sequential** map.
- The legend under the plot names the Z channel and statistic and shows the color range.
- A cell whose Z samples are all missing (blank, or an ECU "no reading" value) is left empty, though its samples still count as hits.
- Values are shown as logged; unit preferences are not applied to the scatter plot axes.

**Use cases:**

- **AFR over RPM × MAP (Min / Max)** - Find the leanest and richest spots across the fuel map
- **Ignition vs RPM** - Visualize the timing curve
- **TPS vs MAP** - Check the throttle-to-load relationship
- **Knock or EGT over RPM × load (Max)** - Find where the worst readings happen

**Interpreting results:**

- **A narrow band** - A strong relationship between X and Y
- **A wide cloud** - Little relationship
- **Separate clusters** - Distinct operating conditions (idle, cruise, boost)
- **Isolated cells** - Transients, or a sensor problem worth a look in the Log Viewer

Scatter plots read the tab's own log, not a second log being compared in that tab.

---

### Histogram Tool

The histogram creates 2D heatmap visualizations for analyzing channel distributions.

**How to use:**

1. Open Tools panel → Select "Histogram"
2. Select **X-axis channel** from the dropdown
3. Select **Y-axis channel** from the dropdown
4. Optionally select **Z-axis channel** for color coding
5. Choose **grid size**: 10x10, 16x16, 20x20, or 25x25
6. Toggle between **"Hit Count"** and **"Average Z-Value"** modes

**Modes:**

- **Hit Count** - Shows how many data samples fall into each grid cell (heat intensity)
- **Average Z-Value** - Colors cells by the average value of the Z-axis channel

**Features:**

- Cells use the theme's **sequential color map** (cividis-style, low to high), not a blue-to-red heat gradient
- **Empty cells are hatched**, so "no samples" never reads as a low value
- **Cell statistics** on hover/click
- **Cursor position tracking** during playback
- Analyze data distributions and correlations
- **Formula filter** (3.6.0) - under the sample filters: keep only samples where a formula is true, with the [formula syntax](#formula-syntax), e.g. `abs(TPS - TPS@-0.2s) < 2` for steady throttle. It is combined with the range filters. **Presets** fill it in when the log has the channels: steady throttle, not in fuel cut, engine warm (70 °C, in the coolant channel's own unit), closed loop active and open loop (Haltech `O2 Control State`). An invalid formula filters nothing and shows its error in red. The export lists the filter.
- **Histogram templates** (3.7.0) - save this setup and apply it to the next log; see [Histogram Templates](#histogram-templates) below.

**Use cases:**

- **RPM vs TPS heatmap** - Visualize where you spend time driving
- **Boost vs RPM colored by AFR** - See AFR distribution across the boost/RPM map
- **MAP vs Timing** - Identify timing patterns across load ranges

#### Histogram Templates

A histogram template (3.7.0) saves the Histogram setup, so you do not have to rebuild it for every log. It records:

- the X, Y and Z channels
- the cell mode (Hit Count or Average Z), the grid size and the custom columns and rows
- the X and Y **Data Range**
- **Min Hits**, the sample filters (channel, min, max, on or off) and the formula filter

**To save:** set up the Histogram, open **Tool Properties**, type a name under **Histogram templates** and click **Save** (or press Enter). X and Y must be set. A template with the same name is replaced.

**To apply:** open a log, pick the template under **Histogram templates** and click **Apply**. Apply replaces the Histogram setup in the current tab. The message after it says how many channels it found and names the ones the log does not have.

How it matches channels is the same as for [plot layouts](#how-channels-are-matched): exact name, then any letter case, then the normalized name when Field Normalization is on. An axis whose channel is missing is left empty, and a sample filter on a missing channel is dropped. A computed channel is used only if it is already applied to the log.

**A pasted table is not saved in a template.** Apply keeps the table you have pasted, with its operation and axis settings. The table is your tune, and a template that brought back an old one would compare the log with the wrong table.

**Delete** needs two clicks. Templates are saved in `histogram_templates.json` in the UltraLog settings folder (the same folder as `plot_layouts.json`, listed under [Where Layouts Are Stored](#where-layouts-are-stored)). A file UltraLog cannot read is copied to `histogram_templates.json.bak` before anything is written, and a message tells you.

---

### Table Generators

**Lambda Delay** and **Accel Enrichment** mine your logs for events and build tuning tables binned by RPM × load or RPM × throttle rate, with per-cell sample counts and confidence, an event inspector, and CSV, clipboard, PNG and PDF export. Setup lives in the Tool Properties panel; the table fills the center panel. They are covered on their own page: [Tuning Table Generators](Tuning-Table-Generators).

---

### Analysis Tools

The Analysis panel provides built-in signal processing and statistical analysis.

**How to use:**

1. Open Tools panel → Select "Analysis"
2. Choose a **category**: Filters, Statistics, AFR, or Derived
3. Select an **analysis tool** from that category
4. Configure **parameters** (varies by tool)
5. Click **"Run Analysis"**
6. Optionally **save results as computed channels**

**Categories:**

#### Filters

Signal processing tools to smooth or process data:

- **Moving Average** - Smooth noisy signals
- **Kalman Filter** - Advanced signal filtering
- **Low-pass Filter** - Remove high-frequency noise
- **High-pass Filter** - Remove low-frequency trends

#### Statistics

Calculate statistical measures:

- **Min/Max** - Find minimum and maximum values
- **Percentiles** - Calculate 25th, 50th, 75th, 95th, 99th percentiles
- **Standard Deviation** - Measure data variability
- **Variance** - Statistical variance
- **Mean/Average** - Average value over range

#### AFR (Air-Fuel Ratio)

Specialized AFR analysis tools:

- **AFR Target Comparison** - Compare actual AFR to target AFR
- **AFR Deviation** - Calculate deviation from stoichiometric
- **Lambda Analysis** - Lambda-specific calculations

#### Derived

Calculate new channels from existing data:

- **Rate of Change** - Calculate derivatives
- **Integration** - Integrate values over time
- **Acceleration** - Calculate acceleration from speed
- **Power Calculation** - Estimate power from torque and RPM

**Saving Results:**

After running an analysis, you can:

- **Preview results** in the analysis panel
- **Save as computed channel** to add to your channel list
- **Export data** - save the result as a computed channel, select it in the Log Viewer and export it as CSV (see [Exporting Data as CSV](#exporting-data-as-csv))

---

## Settings Panel

### Accessing Settings

Click the **Settings** icon (⚙️) in the activity bar to open the Settings panel.

### Settings Categories

The Settings panel consolidates all application settings in one place:

1. **Units** - Unit preferences for measurements
2. **Display** - Visual settings and accessibility
3. **Language** - Interface language selection
4. **Computed Channels** - Manage computed channel library

---

### Units Settings

Configure display units for 8 measurement categories. Changes apply immediately to all displayed values.

| Category | Options | Default |
|----------|---------|---------|
| **Temperature** | Kelvin, Celsius, Fahrenheit | Celsius |
| **Pressure** | kPa, PSI, Bar | kPa |
| **Speed** | km/h, mph | km/h |
| **Distance** | km, miles | km |
| **Fuel Economy** | L/100km, MPG | L/100km |
| **Volume** | Liters, Gallons | Liters |
| **Flow Rate** | L/min, GPM | L/min |
| **Acceleration** | m/s², g | m/s² |

**Note:** Unit conversion is display-only. Your original data is never modified.

---

### Display Settings

Visual settings and accessibility options.

#### Ultra Intensity

Slider: **0-100**

- Controls how much neon the interface wears: glow, gradients, and at high values a grid floor under the chart
- Named stops: **Stealth** (0, default), **Night Drive** (35), **Neon** (70) and **Ultra** (100)
- Also in the theme menu at the end of the menu bar, which shows the current level
- Never changes your data colors or text contrast
- Locked while High contrast is on

#### Color Blind Mode

Toggle: **On/Off**

- Color blind safe data colors (Okabe-Ito, 8 colors)
- The cividis sequential map and a blue/orange diverging map for heatmaps
- Dashed and labelled lines
- Stronger text contrast and a white cursor
- See [Accessibility Features](#accessibility-features) for details

#### High Contrast

Toggle: **On/Off**

- Black grounds, white text and outlined controls
- Neon effects are off
- Locks the Ultra intensity slider

#### Font Size

Options: **S (Small), M (Medium), L (Large), XL (Extra Large)**

- Scales all UI text for improved readability
- Default: M (Medium)
- Useful for high-DPI displays or accessibility needs

#### Saved Settings

Your unit, display, theme (Ultra intensity, Color blind mode, High contrast), font size, normalization and export choices are saved automatically and restored the next time you start UltraLog.

#### Cursor Tracking

Toggle: **On/Off**

- When enabled, chart automatically scrolls to keep cursor centered
- Useful for scrubbing through long logs
- Default: Off

#### Field Normalization

Toggle: **On/Off**

- Maps ECU-specific channel names to standardized names
- Example: "Act_AFR", "AFR1", "Aft" all become "AFR"
- Helps compare data across different ECU systems
- Default: Off

#### Normalization Editor

Button: **Open Normalization Editor**

Create custom field name mappings:

1. Click "Open Normalization Editor"
2. Enter **source name** (ECU-specific)
3. Enter **target name** (standardized)
4. Click **Add**
5. Mappings apply immediately

**Note:** Custom mappings are saved with your settings and restored the next time you start UltraLog.

---

### Language Settings

Configure the interface language for UltraLog.

#### Language Selection

Dropdown: **Select Language**

UltraLog supports 15 languages:

| Language | Native Name |
|----------|------------|
| **English** | English |
| **Spanish** | Español |
| **German** | Deutsch |
| **French** | Français |
| **Italian** | Italiano |
| **Portuguese (Brazil)** | Português (Brasil) |
| **Portuguese (Portugal)** | Português (Portugal) |
| **Chinese (Simplified)** | 简体中文 |
| **Japanese** | 日本語 |
| **Hindi** | हिन्दी |
| **Arabic** | العربية |
| **Bengali** | বাংলা |
| **Russian** | Русский |
| **Urdu** | اردو |
| **Indonesian** | Bahasa Indonesia |

**Features:**

- UI text and menus update immediately when language is changed
- Language preference persists across application restarts
- All core UI elements are translated
- Default: English

**Note:** Channel names and data from log files remain in their original language - only the UltraLog interface is translated.

---

### Computed Channels Settings

Button: **Open Computed Channels Manager**

Manage your library of computed channel templates. See [Computed Channels](#computed-channels) section below for full details.

---

## Computed Channels

Computed channels (also called virtual or math channels) allow you to create custom data channels from mathematical formulas.

### Opening the Manager

**Settings panel → Computed Channels → "Open Computed Channels Manager"**

### Creating a Formula

1. Click **"+ New Channel"** in the Computed Channels window
2. Fill in the form:
   - **Name:** Display name (e.g., "Boost Delta")
   - **Formula:** Mathematical expression (e.g., `MAP - "Barometric Pressure"`)
   - **Unit:** Display unit (e.g., "kPa", "%", "deg")
   - **Description:** Optional notes
3. Click **"Save"**

### Formula Syntax

**Operators:**

- Arithmetic: `+`, `-`, `*`, `/`, `^` (power)
- Parentheses: `(`, `)` for grouping
- Comparison: `<`, `<=`, `>`, `>=`, `==`, `!=` give 1 (true) or 0 (false) (3.6.0)
- Logic: `&&` (and), `||` (or), `!` (not) (3.6.0)

Precedence, lowest first: `||`, `&&`, comparisons, `+ -`, `* / %`, unary `- !`, `^`.
Comparisons do not chain: write `a < b && b < c`, not `a < b < c`.

**Conditions (3.6.0):**

- `if(condition, a, b)` gives `a` when the condition is true, else `b`.
- Any value that is not 0 is true. A missing reading (NaN) is not true, and `!` of it is not
  true either. It fails every comparison, so `!=` and `!(...)` around a comparison are true for
  it: `RPM != 0` keeps a missing RPM.
- `!` binds tighter than a comparison: write `!(RPM > 3000)`, not `!RPM > 3000`.
- A result that is NaN or infinite is written as 0. `if` is reserved: quote a channel named `If`.
- Example: `if(RPM > 3000 && TPS > 80, AFR, 0)` shows AFR at high rpm and wide throttle, 0
  elsewhere. `abs(TPS - TPS@-0.2s) < 2` is 1 while the throttle is steady.

**Functions:**

- Trigonometry: `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`
- Hyperbolic: `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`
- Math: `sqrt`, `abs`, `exp`, `ln`, `log2`, `log10` (`log` is not defined: use `ln` or `log10`)
- Rounding: `floor`, `ceil`, `round`, `trunc`
- Comparison: `max`, `min`
- Windows and power (4.0.0): `smooth`, `rate`, `accel_hp`, `aero_hp`, `roll_hp`, `lb` (see below)

**Window and power functions (4.0.0):**

![Formula functions in the formula editor](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-13-formula-functions.png)

| Function | Result |
|---|---|
| `smooth(x, 0.5)` | Mean of `x` over a window of 0.5 seconds |
| `rate(x, 0.5)` | Change of `x` per second, over a window of 0.5 seconds |
| `accel_hp(speed, kg, 0.5)` | Power that accelerates the car |
| `aero_hp(speed, cd, m2)` | Power against air drag |
| `roll_hp(speed, kg, crr)` | Power against rolling resistance |
| `lb(1500)` | Pounds to kg |

- Windows are in seconds, so a formula gives the same answer whatever the log rate is. They are centred, so they add no delay.
- NaN and infinite values are left out of a window, not turned into 0.
- The power functions read a speed channel in the unit your log uses (km/h, mph, m/s, knots or ft/s). If you multiply or divide the speed first, the result is taken as km/h. On a log in another unit UltraLog asks you to convert it, for example `Speed * 1.609344`. If the log gives no unit for the channel, UltraLog tells you what to write.
- Power is an estimate at the wheels in hp. It ignores wind, road grade and the inertia of the wheels and engine.
- These names are functions only where a `(` follows. A channel called `rate` still works. `if` is reserved: quote a channel named `If`.

**Constants:**

- `pi` - Pi (3.14159...)
- `e` - Euler's number (2.71828...)
- `tau` - Tau (2π)
- `phi` - Golden ratio (1.61803...)

**Channel References:**

Simple names:

```text
RPM
TPS
MAP
```

Names with spaces (use quotes):

```text
"Manifold Pressure"
"Coolant Temp"
"Engine Speed"
```

**Time-Shifting:**

Reference past or future values:

Index-based (by sample count):

```text
RPM[-1]           Previous sample
RPM[-2]           Two samples ago
RPM[+1]           Next sample
```

Time-based (in seconds):

```text
Boost@-0.5s       Value 0.5 seconds ago
AFR@-0.1s         Value 100ms ago
TPS@+0.2s         Value 0.2 seconds in the future
```

### Example Formulas

**Simple Arithmetic:**

```text
RPM * 0.5
Half the RPM value

TPS / 100
Convert TPS from percent to decimal
```

**Channel Combination:**

```text
"Manifold Pressure" - "Barometric Pressure"
Calculate gauge pressure

max(AFR1, AFR2)
Maximum of two AFR sensors

(AFR1 + AFR2) / 2
Average AFR from two sensors
```

**Rate of Change:**

```text
RPM - RPM[-1]
RPM change per sample

(Boost - Boost[-10]) / 0.1
Boost rate of change (assuming 10Hz logging)
```

**Time-Shifted Calculations:**

```text
(Boost@-0.5s - Boost) / 0.5
Boost rate over last 0.5 seconds

RPM - "Engine Speed"[-5]
RPM difference from 5 samples ago
```

**Complex Math:**

```text
sqrt(TPS * MAP / 100)
Complex calculation

abs("Coolant Temp" - 90)
Temperature deviation from 90°C
```

### Using Computed Channels

1. Create and save a formula in the library
2. Click **"Apply to File"** next to the formula
3. The computed channel appears in your channel list (Channels panel)
4. Select it like any other channel to visualize

### Library Management

**Persistence:**

- Templates are saved automatically to disk
- Persist across application restarts
- Stored in JSON format:
  - Linux: `~/.config/ultralog/computed_channels.json`
  - macOS: `~/Library/Application Support/UltraLog/computed_channels.json`
  - Windows: `%APPDATA%\UltraLog\computed_channels.json`

**Editing:**

- Click **"Edit"** on any template to modify
- Changes are saved immediately

**Deleting:**

- Click **"Delete"** on any template to remove
- Deletion is permanent but can be recreated

**Reusability:**

- One template can be applied to multiple log files
- Formulas automatically adapt to available channels in each file
- If a referenced channel doesn't exist, you'll see an error

### Validation

UltraLog validates formulas before saving:

- Checks for syntax errors
- Verifies all referenced channels exist
- Tests evaluation with sample data
- Shows helpful error messages

---

## Exporting

### The Export Dialog

Open the Export dialog from any of these:

- **File menu → Export...**
- The **Export...** button in the Tools panel
- `Ctrl/Cmd + E` (this no longer saves a PNG at once)

In the dialog:

1. Under **Format**, choose **PDF** or **PNG** (or **CSV** in the Log Viewer, see [Exporting Data as CSV](#exporting-data-as-csv))
2. Choose a theme:
   - **Paper** - Light. The default; prints cleanly.
   - **Graphite** - Dark, ink-saving grey.
3. Click **Export PDF** or **Export PNG**, then choose a save location and filename

UltraLog remembers your choices. The theme is remembered separately for each format.

Exports always use the color blind safe palette, so anyone you share them with can read them. They ignore the Ultra intensity, Color blind mode and High contrast settings.

### What Is in an Export

Every export is the same sheet:

- The UltraLog lockup
- A title (the file name or the tool name)
- The time range, with the record and channel counts
- The chart or table
- A legend or color scale
- A footer with ultralog.co, the version and the export date

| Format | Size | Notes |
|--------|------|-------|
| PNG | 1920×1080 | Fixed size, whatever the window size |
| PDF | A4 landscape | Vector, with real, selectable text |

PDF fonts are embedded, so symbols such as − λ ° and non-Latin channel names print correctly.

### What Each Tool Exports

| Tool | Export contents |
|------|-----------------|
| Log Viewer | The visible time range of the chart |
| Scatter Plots | Both plots side by side, each colored by hits or by its Z channel, with its own color scale when the two differ |
| Histogram | The grid as the tool shows it: custom ranges, sample filters and minimum-hits blanking are applied |
| Lambda Delay / Accel Enrichment / Fuel Correction / Knock Map | The table with values, count badges and edge labels (see [[Tuning-Table-Generators]]) |

### Copy Image

**Copy image** in the Export dialog copies just the chart or table to the clipboard, without the header or footer. Paste it into a document or message.

### Exporting Data as CSV

In the Log Viewer, the Export dialog has a third format, **CSV**. It writes the data of the selected channels, not a picture:

1. Select the channels you want in the Log Viewer (computed channels too)
2. Open the Export dialog and choose **CSV**
3. Under **Range**, choose:
   - **Full log** - every record of the log
   - **Visible range** - only the records in the chart's current zoom (the same range a PDF or PNG of the chart shows)
4. Click **Export CSV**, then choose a save location and filename

The file has:

- A `Time (s)` column, then one column per selected channel
- Channel names as the legend shows them (normalized names when field normalization is on), with the display unit, for example `Coolant Temp (°F)`
- Values converted to your unit preferences
- One row per record. A missing value is an empty cell

The file opens directly in Excel, Numbers, LibreOffice and Google Sheets, including symbols such as ° and λ. UltraLog remembers the range you chose.

A selected channel that cannot be lined up with the log's records, for example a computed channel that has not been evaluated, is left out. The message after the export tells you how many were left out.

CSV is offered in the Log Viewer only. The table generators have their own CSV export (see [[Tuning-Table-Generators]]).

---

## About Window

**Help → About UltraLog** shows:

- The version
- The license (AGPL-3.0)
- Links: **Website** (ultralog.co), **Documentation**, **Source code**, **Report Issue** and **Support Development**
- A **Check for Updates** button

---

## Accessibility Features

### Color Blind Mode

**Location:** Settings panel → Display → Color blind mode

Designed for deuteranopia, protanopia and tritanopia. It changes:

- **Data colors** - An 8-color Okabe-Ito palette
- **Heatmaps** - The cividis sequential map, and a blue/orange diverging map for signed values
- **Lines** - Dashed and labelled, so series differ by more than color
- **Text and cursor** - Stronger text contrast and a white cursor

Series beyond the 8 palette colors repeat the colors dashed, then dotted. Status messages always show an icon plus words, never color alone.

### High Contrast

**Location:** Settings panel → Display → High contrast

Black grounds, white text and outlined controls. The neon effects are off and the Ultra intensity slider is locked.

### Ultra Intensity

**Location:** Settings panel → Display → Ultra intensity

Sets how much neon the interface wears, from Stealth (0) to Ultra (100). It never changes data colors or text contrast, so it is safe to turn up or down for taste.

### Font Scaling

**Location:** Settings panel → Display → Font Size

Four sizes available:

- **S (Small)** - Compact UI for small screens
- **M (Medium)** - Default size, good for most displays
- **L (Large)** - Larger text for readability
- **XL (Extra Large)** - Maximum size for accessibility or high-DPI displays

Font size is saved with your other settings.

### Custom Font

UltraLog uses the **Outfit** typeface for:

- Clear readability
- Consistent appearance across platforms
- Good distinction between similar characters

### Toast Notifications

Non-intrusive notifications appear for:

- File load success/failure
- Export completion
- Errors and warnings

---

## Keyboard Shortcuts

### Global Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + O` | Open file |
| `Ctrl/Cmd + W` | Close current tab |
| `Ctrl/Cmd + E` | Open the Export dialog |
| `Ctrl/Cmd + 1` … `9` | Switch tool (Log Viewer, Scatter Plot, Histogram, Lambda Delay, Accel Enrichment, Fuel Correction, Pulls, Health, Knock Map) |
| `M` | Add a marker at the cursor or on the selected range (Log Viewer) |
| `Ctrl/Cmd + F` | Find by condition |
| `Ctrl/Cmd + G` / `Ctrl/Cmd + Shift + G` | Next / previous place found |
| `Shift` + drag on the chart | Select a range for the statistics |
| `Shift` + click on the chart | Clear the range |

### Playback Shortcuts

| Shortcut | Action |
|----------|--------|
| `Space` | Play/Pause toggle |
| `Escape` | Stop playback |

---

## Tips and Best Practices

### Performance

- UltraLog handles large files well, but loading may take a few seconds for 50MB+ files
- Use release builds for best performance
- Close unused tabs to free memory

### Analysis Workflow

1. **Start wide** - Load the full log and play through at 1x
2. **Identify areas of interest** - Note any anomalies or events
3. **Zoom in** - Use scroll to zoom on specific areas
4. **Compare channels** - Add related channels to identify correlations
5. **Use tools** - Scatter plot and histogram for deeper analysis
6. **Document** - Export charts for records or sharing

### Channel Selection

- Start with essential channels: RPM, AFR, MAP, TPS
- Add diagnostic channels as needed
- Remove channels you're not currently analyzing
- Use search to quickly find specific channels

---

## Next Steps

- [[Supported-ECU-Formats]] - Detailed ECU format information
- [[Unit-Conversion]] - Complete unit reference
- [[Troubleshooting]] - Common issues and solutions
- [[FAQ]] - Frequently asked questions

# Claude and MCP

UltraLog has a built-in MCP (Model Context Protocol) server. Claude, or any other MCP client, can use it to read your open logs, run the same analysis as the app, and change what the app shows.

The server starts with UltraLog. It listens only on your own computer, at:

```
http://localhost:52453/mcp
```

Nothing goes over the internet from this server. Claude sees only what its tools return.

## Connect Claude

**Claude Code:** run this once, with UltraLog open:

```bash
claude mcp add --transport http ultralog http://localhost:52453/mcp
```

**Claude Desktop:** add this to `claude_desktop_config.json` (Settings → Developer → Edit Config), then restart Claude Desktop:

```json
{
  "mcpServers": {
    "ultralog": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:52453/mcp"]
    }
  }
}
```

This needs Node.js. UltraLog must be open while you use the tools.

## What you can ask

- "Load my last log and tell me where it ran lean under load."
- "Find the pulls in both logs, set the car to my Mini at 750 kg and compare peak power."
- "Make a fuel correction table from these three logs on my fuel table, and show it."
- "Compare this log with yesterday's, offset by 2.3 s, and show the boost view."
- "Mark every place where knock retard is over 2 degrees."
- "What is the lap delta against my best lap at the hairpin?"

## How the tools behave

- **Read tools change nothing.** A `get_*`, `find_*`, `list_*` or `run_*` tool works out its answer and returns it. It does not move the cursor, select channels or change the screen.
- **Setup tools save at once.** A car, a track, pull settings, health picks and markers are written to UltraLog's settings folder, as when you change them in the app. A name already in use is refused unless the call says `replace: true`. Deleting a car needs `confirm: true`.
- **View tools change the screen.** `show_*`, `apply_starter_view`, `set_same_scale`, `compare_logs` and `set_active_tool` bring the file's tab to the front.
- **Units.** Values are in the log's own units, or in SI for worked-out figures (power in W, torque in N·m, distance in m). Every value names its unit. Where the screen shows another unit, `display_unit` says which.
- **Text is English**, whatever language the app is in. Every reason and warning also has a stable id.
- **Large answers are cut down, never lost.** A series is downsampled to `max_points` (2000 by default, at most 10,000) with peaks kept. A list has a cap and says `total` and `truncated`. Statistics are always worked out on the full log.
- **Estimates stay estimates.** Pull power is an estimate from the car's weight and the RPM rise, and the health report is evidence, not a verdict on the engine. The answers say so.

## Tools

### Files and the chart

| Tool | What it does |
|---|---|
| `get_state` | Open files, the selected channels, cursor, tool shown, each tab's plots and compared logs, and whether each file has a tune |
| `load_file`, `close_file` | Open or close a log |
| `set_time_unit` | Correct a time unit UltraLog had to guess (s or ms) |
| `list_channels` | The channels of a log, with units |
| `select_channel`, `deselect_channel`, `deselect_all_channels` | Change the chart's channels |
| `set_time_range`, `set_cursor` | Zoom the chart or move the cursor |
| `play`, `pause`, `stop` | Playback |
| `get_cursor_values` | Every selected channel at the cursor, every compared log included |
| `show_chart`, `show_scatter_plot` | Switch to the Log Viewer, or show a scatter plot (optionally coloured by a third channel) |
| `set_active_tool` | Switch to any of the nine tools |
| `list_starter_views`, `apply_starter_view` | The ready-made views a log has channels for, and apply one |
| `set_same_scale` | Same scale on one plot or every plot |
| `compare_logs` | Add a log as B or C, remove it, or set its offset |

### Data and analysis

| Tool | What it does |
|---|---|
| `get_channel_data` | A channel's values over a time range |
| `get_channel_stats` | Min, max, mean, deviation, median and change of a channel |
| `get_range_stats` | Min, mean, max and change of up to 50 channels over a range |
| `find_peaks`, `correlate_channels` | Peaks of a channel, and the correlation of two |
| `evaluate_formula` | A formula over the log, without adding a channel |
| `create_computed_channel`, `delete_computed_channel`, `list_computed_channels` | Computed channels |
| `find_places` | Every place where a condition formula is true |
| `get_spectrum` | The frequency spectrum of a channel over a range, with its peaks |
| `show_spectrum` | Open the Frequency window on a channel and range |
| `get_histogram` | A histogram grid: hit count, or the mean, min or max of a third channel |

### Tables and tunes

| Tool | What it does |
|---|---|
| `run_table_generator` | Lambda Delay, Accel Enrichment, Fuel Correction or Knock Map over up to 8 logs, on default axes, your own edges, a pasted table or a tune table. With `show: true` the table goes into the tool |
| `get_tune`, `get_tune_table` | The tune in a log (or an opened `.msq`) and one of its tables |
| `attach_tune` | Open a `.msq` for a log, as File → Open tune does |

### Pulls (virtual dyno)

| Tool | What it does |
|---|---|
| `find_pulls`, `get_pull_curve` | The pulls of a log, and the power and torque curve of one |
| `list_vehicles`, `save_vehicle`, `delete_vehicle` | The saved cars |
| `set_pull_setup` | A log's car, channels, full throttle, weather and SAE correction, the gear of a pull, and the smoothing |

### Health and markers

| Tool | What it does |
|---|---|
| `get_health_report` | The health report; optional `limits` check again with other limits for that answer only |
| `set_health_picks` | The channel each health check reads |
| `list_markers`, `add_marker`, `delete_marker`, `edit_marker` | Markers and their notes |
| `mark_places` | A marker on every place a formula is true (100 per call, 500 per log) |

### Lap timing

| Tool | What it does |
|---|---|
| `get_laps` | Laps, sector times, best and theoretical best |
| `set_lap_line` | Put the start/finish line at a position or time, back where UltraLog puts it, or use a saved track |
| `set_lap_sectors` | Number of sectors, or move one split |
| `set_reference_lap` | Best lap, a lap number, or a lap of a compared log |
| `show_lap_delta` | Make or remove the lap channels |
| `get_lap_overlay` | A channel over two laps by distance, with the time delta |
| `save_track` | Save the line, splits and best lap's path as a track |

## What MCP does not do

- **No exports to a file.** A path chosen by a model could write anywhere on your disk. Export from the app.
- **No change to the app's settings**, such as units, language or the health limits.

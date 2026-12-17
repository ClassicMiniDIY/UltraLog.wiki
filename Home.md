# Welcome to the UltraLog Wiki

UltraLog is a high-performance, cross-platform desktop application for viewing and analyzing ECU (Engine Control Unit) log files from automotive performance tuning systems.

## Quick Links

| Getting Started     | Reference                 | Support             |
| ------------------- | ------------------------- | ------------------- |
| [[Installation]]    | [[Supported-ECU-Formats]] | [[Troubleshooting]] |
| [[Getting-Started]] | [[Unit-Conversion]]       | [[FAQ]]             |
| [[User-Guide]]      | [[Field-Normalization]]   | [[Development]]     |
|                     | [[Legal]]                 | [[Contributing]]    |

## Key Features

- **Multi-channel visualization** - Plot up to 10 data channels simultaneously
- **High-performance** - LTTB downsampling handles millions of data points smoothly
- **Multiple ECU support** - Haltech, ECUMaster EMU Pro, RomRaider, Speeduino, rusEFI, AiM, Link ECU, Emerald, MegaSquirt, TunerStudio MSL, MHD Tuning, Motorsport Electronics, Woolich Racing Tuned, BlueDriver, DynamicEFI, Locomotive, RaceChrono, and Torque Pro
- **Advanced analysis tools** - Histogram, scatter plot, signal filters, statistical analysis, AFR tools
- **Computed channels** - Create virtual channels from mathematical formulas with time-shifting, smoothing windows and power functions
- **Log compare** - Overlay up to three logs (A, B and C) in one tab, each with its own offset
- **Cross-platform** - Windows, macOS, and Linux
- **Unit conversion** - Metric/Imperial for temperature, pressure, speed, and more
- **Night Drive theme** - One dark theme with an adjustable Ultra intensity, plus Color blind mode and High contrast
- **Range statistics and frequency view** - Shift+drag a range for Min, Mean, Max and Change, then see the spectrum of one channel ([[Range-Statistics]])
- **Find and markers** - Step through the places where a formula is true, and keep notes on a log ([[Find-and-Markers]])
- **Starter views and Same scale** - Ready-made plots from your log's channels, and one range for a value and its target ([[Starter-Views]])
- **Pulls (virtual dyno)** - Full-throttle pulls over RPM with estimated wheel power and torque ([[Pulls]])
- **Health report** - Checks every log when it opens and lists the places worth a look ([[Health-Report]])
- **Table tools** - Lambda delay, accel enrichment, [[Fuel-Correction]] and [[Knock-Map]], with tables read from a tune ([[Tune-Tables]])
- **Lap timing** - Start/finish line, lap and sector times, delta to a reference lap ([[Lap-Timing]])
- **Claude and MCP** - Claude can read your logs, run every analysis and drive the app through the built-in MCP server ([[Claude-and-MCP]])
- **Export** - One Export dialog for PNG and PDF sheets in a light Paper or dark Graphite theme, and CSV data export of the selected channels
- **Accessibility** - Color blind safe palette, High contrast mode and adjustable font sizes

## Supported ECU Systems

| ECU System              | Status       | File Format              |
| ----------------------- | ------------ | ------------------------ |
| Haltech                 | Full Support | CSV from NSP             |
| ECUMaster EMU Pro       | Full Support | CSV export               |
| RomRaider               | Full Support | CSV from Logger          |
| Speeduino               | Full Support | MLG binary               |
| rusEFI                  | Full Support | MLG binary               |
| AiM                     | Full Support | XRK/DRK binary           |
| Link ECU                | Full Support | LLG binary               |
| Emerald                 | Full Support | LG1/LG2 binary           |
| MegaSquirt              | Full Support | CSV from TunerStudio     |
| TunerStudio MSL         | Full Support | MSL from TunerStudio or RealDash |
| Woolich Racing Tuned    | Full Support | CSV from WRT software    |
| MHD Tuning              | Full Support | CSV from MHD app         |
| BlueDriver OBD-II       | Full Support | CSV from BlueDriver app  |
| Motorsport Electronics  | Full Support | CSV from ME Tuner        |
| DynamicEFI              | Full Support | CSV from EBL WhatsUp     |
| Locomotive              | Full Support | CSV from datalogger      |
| RaceChrono              | Full Support | CSV v3 export            |
| Torque Pro              | Full Support | trackLog CSV from the app |
| AEM                     | Coming Soon  | -                        |
| MoTeC                   | Coming Soon  | -                        |

## System Requirements

### Minimum Requirements

- **OS:** Windows 10, macOS 10.15, or Linux (most distributions)
- **RAM:** 4 GB
- **Storage:** 50 MB for application
- **Display:** 1280x720 resolution

### Recommended

- **RAM:** 8 GB or more (for large log files)
- **Display:** 1920x1080 or higher

## Getting Help

- **GitHub Issues:** [Report bugs or request features](https://github.com/SomethingNew71/UltraLog/issues)
- **Troubleshooting:** See the [[Troubleshooting]] page for common issues
- **FAQ:** Check the [[FAQ]] for frequently asked questions

## Version Information

- **Current Version:** 4.0.0
- **License:** AGPL-3.0
- **Author:** Cole Gentry

## Open Source Commitment

UltraLog is committed to open-source values:

- **AGPL-3.0 Licensed** - Free to use, modify, and distribute
- **[Open Invention Network](https://openinventionnetwork.com) Member** - Part of the largest patent non-aggression community protecting Linux and open source
- **Documented Format Specifications** - Published for community benefit and interoperability

See [[Legal]] for full details on licensing, trademarks, and our OIN membership.

## Related Projects

- [Classic Mini DIY](https://classicminidiy.com) - Classic Mini enthusiast website with tools and resources

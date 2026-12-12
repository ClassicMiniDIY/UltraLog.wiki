# Privacy & Analytics

UltraLog respects your privacy while collecting minimal, anonymous usage data to help improve the application.

---

## Overview

Starting with version 1.5.0, UltraLog includes anonymous analytics powered by [PostHog](https://posthog.com/). This data helps the development team understand how the application is used and prioritize new features.

**Key Privacy Principles:**

- **No personal data** is ever collected
- **No log file content** is ever transmitted
- **No file names or paths** are sent
- All data is **anonymous** and cannot be traced to you
- Analytics are used solely to **improve UltraLog**

---

## What Data Is Collected

UltraLog collects the following anonymous usage events:

| Event                     | Data Collected                              | Purpose                                  |
| ------------------------- | ------------------------------------------- | ---------------------------------------- |
| `app_started`             | App version, platform (Windows/macOS/Linux) | Track active installations               |
| `file_loaded`             | ECU type (e.g., "Haltech"), file size in KB | Understand which ECU formats are popular |
| `channel_selected`        | Number of channels selected                 | Understand typical usage patterns        |
| `chart_exported`          | Export format and tool (for example PNG, PDF, CSV or Copy image) | Track feature usage                      |
| `file_load_failed`        | File extension, first 8 bytes of a binary file (or just `text`), file size in KB | Find the log formats people try to open that UltraLog cannot read yet |
| `tool_switched`           | Tool name (Log Viewer, Scatter Plot, Histogram, Lambda Delay, Accel Enrichment) | Understand which features are used |
| `playback_started`        | Playback speed multiplier                   | Track playback feature usage             |
| `colorblind_mode_toggled` | Enabled/disabled                            | Track accessibility feature usage        |
| `high_contrast_toggled`   | Enabled/disabled                            | Track accessibility feature usage        |
| `ultra_intensity_changed` | Ultra intensity slider value (0-100)        | Understand theme preferences             |
| `update_checked`          | Whether update was available                | Track update adoption                    |

### Files that fail to load

Added in the first release after 3.3.0. When UltraLog cannot open a file, it sends a `file_load_failed` event with exactly three values:

- **`extension`** - the file extension in lowercase, for example `csv` or `mlg`. An extension longer than 12 characters, or one with characters other than letters, digits, `-` and `_`, is sent as `other`. A file with no extension is sent as `none`.
- **`magic_hex`** - for a binary file, its first 8 bytes as hex, for example `4845505300000000`. Most binary log formats start with a fixed signature (a "magic number"), so these bytes identify the format and nothing else. For a text file only the word `text` (or `utf16-text`, or `empty`) is sent, because the first bytes of a text file can be your own data.
- **`file_size_kb`** - the file size in KB.

UltraLog never sends the file name, the path, the error message or any other part of the file.

### Common Properties

Every event includes:
- **App version** (e.g., "1.6.0")
- **Platform** (windows, macos, or linux)
- **Anonymous session ID** (random UUID, not persistent)

---

## What Is NOT Collected

UltraLog explicitly **does not** collect:

- Your name, email, or any personal information
- IP addresses (PostHog is configured not to store these)
- File names or file paths
- Log file contents or data values
- Channel names from your ECU
- Screenshots or visual data
- Crash reports or error logs (a file that fails to load sends only the three values above, never the error)
- System specifications beyond OS type
- Location data
- Any identifiable information

---

## How Data Is Stored

Analytics data is sent to PostHog's servers using HTTPS encryption:

- **Provider**: [PostHog](https://posthog.com/)
- **Data Center**: PostHog Cloud (US)
- **Retention**: 90 days
- **Encryption**: TLS 1.3 in transit
- **Access**: Only the UltraLog development team

---

## Session Identification

Each time you launch UltraLog, a new random UUID is generated as your session ID. This ID:

- Is **not** stored on disk
- Is **different** every time you launch the app
- Cannot be used to identify you across sessions
- Cannot be linked to any personal information

This means even PostHog cannot track you across different sessions or identify you as a returning user.

---

## Website (ultralog.co)

The website sets no cookies and writes nothing to your browser's storage. It sends one anonymous event, `site_download_clicked`, when you click a download link. The event goes to the same PostHog project as the app.

| Property | Example | Meaning |
|---|---|---|
| `platform`, `arch` | `windows`, `x86-64` | The build you clicked |
| `version` | `v3.5.1` | The release |
| `asset` | `ultralog-windows.zip` | The file name |
| `placement` | `hero`, `card`, `card-alt`, `hero-alt`, `table` | Which link on the page |
| `page` | `/download` | The page path, without query string or anchor |
| `detected_platform`, `detected_arch` | `windows`, `null` | What your browser reported, if anything |

- The event has a random ID that exists only for that page load. It is not stored, so two visits cannot be linked.
- PostHog creates no person profile for it.
- PostHog is configured not to store IP addresses.
- **No event is sent** if your browser sends Do Not Track or Global Privacy Control.
- The website collects no page views and no other events.

---

## Technical Implementation

Analytics are implemented in [`src/analytics.rs`](https://github.com/ClassicMiniDIY/UltraLog/blob/main/src/analytics.rs). Events go to one background thread, which sends each to PostHog's capture API over HTTPS and ignores any error:

```rust
// One background thread sends the events; errors are ignored
while let Ok(event) = rx.recv() {
    let _ = ureq::post(POSTHOG_API_URL).send_json(&event);
}
```

Key implementation details:

- Events are **non-blocking** (sent from a background thread)
- Failed events are **silently dropped** (no retries, no error messages)
- Analytics code is **isolated** and cannot access your log data
- The app functions normally even if analytics fail

---

## Why Collect Analytics?

Anonymous usage data helps the UltraLog team:

1. **Prioritize ECU support** - Know which formats are most requested
2. **Focus development** - Understand which features are actually used
3. **Fix issues** - Identify common error scenarios
4. **Improve accessibility** - Track adoption of accessibility features
5. **Plan releases** - Understand update adoption rates

---

## Your Rights

As analytics are completely anonymous with no persistent identifiers:

- There is no personal data to delete
- There is no account to manage
- Sessions cannot be linked together
- You cannot be identified from the collected data

---

## Disabling Analytics

Currently, analytics cannot be disabled through the UI. If you have strong privacy concerns:

1. **Network blocking**: Block outbound connections to `us.i.posthog.com`
2. **Firewall rules**: Add a firewall rule for the PostHog domain
3. **Build from source**: Remove the analytics module and recompile

A UI toggle for disabling analytics is being considered for a future release.

---

## Contact

If you have questions about privacy or data collection:

- **GitHub Issues**: [Open an issue](https://github.com/ClassicMiniDIY/UltraLog/issues)
- **Discussions**: [GitHub Discussions](https://github.com/ClassicMiniDIY/UltraLog/discussions)

---

## Changes to This Policy

This privacy policy may be updated as UltraLog evolves. Changes will be documented in release notes and this page will be updated accordingly.

**Last Updated**: December 2026

---

## See Also

- [[FAQ]] - Frequently asked questions
- [[Getting-Started]] - Quick start guide
- [PostHog Privacy Policy](https://posthog.com/privacy)

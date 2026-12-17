# Find by Condition and Markers

UltraLog 4.0.0 adds two tools for finding places in a log and keeping them: **Find by condition** and **Markers**.

---

## Find by condition

Find steps through every place in the log where a formula is true.

![Find by condition: the places marked along the top of the chart](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-04-find-by-condition.png)

1. Press **Ctrl/Cmd + F**, or open **Tool Properties** in the Log Viewer.
2. Type a formula, for example `RPM > 4000 && TPS > 80`, or pick a preset. Press **Enter**.
3. Press **Enter** again for the next place and **Shift + Enter** for the previous one. From the chart, use **Ctrl/Cmd + G** (next) and **Ctrl/Cmd + Shift + G** (previous).

Every place is marked along the top of the chart. **Range stats** next to the arrows shows the statistics for the place you are on (see [[Range-Statistics]]).

Notes:

- A formula is true where it is not zero. A missing reading fails both `x` and `!x`. The formula syntax is the one in [[User-Guide]] under Computed Channels.
- Find searches log A only.
- A new search can stay where the cursor is. A step always moves.
- Places are stored as record numbers. Changing the formula or the time unit of the file drops them.
- Steps compare records, not times, because some logs repeat timestamps.
- Very noisy conditions are drawn joined, so the chart stays fast.

---

## Markers and notes

A marker is a named point, or a range, in a log. UltraLog keeps it for the next time you open the log.

![Markers on the chart and the Markers list](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-05-markers.png)

1. Put the cursor on a place in the log, or select a range with **Shift** + drag. Press **M** and type a note.
2. The marker shows as a flag on the chart. Click the flag to move the cursor there. The **Markers** list in **Tool Properties** has all of them.
3. After a search, **Mark all** marks every place found, up to 100.

Where they are kept:

- UltraLog keeps markers in its settings folder, one file per log. It does not change the log.
- A log is found again by its content, not by its path. Renaming or moving the log keeps its markers.
- The record number is the position. If the log has a different number of records later, UltraLog places the marker by its time.
- Use **Export** and **Import** in the Markers list to share markers. Any marker file can be imported. A file from another log is placed by time, after you agree.
- If a save fails, the markers stay in memory and you keep working with them.
- While you compare logs, markers of log B show at B's offset with a **B** tag. **Add marker** always writes to log A.
- PDF and PNG exports show markers. Claude can list, add and delete them through MCP (`list_markers`, `add_marker`, `delete_marker`).

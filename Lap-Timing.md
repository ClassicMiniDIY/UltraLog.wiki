# Lap Timing

UltraLog 4.0.0 times laps on a start/finish line. It gives lap and sector times, the best and theoretical best lap, and the time gained or lost against a reference lap. It is for logs with GPS, and it works in the **Track Map** (see [[User-Guide]]).

![Lap timing in the Track Map: the line, the lap list and the sectors](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-09-lap-timing.png)

---

## The start/finish line

UltraLog puts a line where the car first comes back round. **That line is not the real start/finish line, and it is not taken from the logger.** Drag it to the real line on the Track Map. A drag elsewhere pans the map. When you release, the line is placed square to the track at the nearest point.

- A lap is timed where the car crosses the line, between two GPS fixes. The time is worked out between the fixes, so it is accurate to about 10 ms at 10 Hz and 0.1 s at 1 Hz.
- A crossing counts in the line's direction only.
- UltraLog refuses an automatic line when no lap is a circuit lap: for example a queue, or a hill climb that returns on the same road.
- Nothing crosses a recording join or a gap in time. A lap never spans two recordings.

---

## Laps and sectors

- **Laps** (in the Track Map) lists every lap with its sector times, the gap to the best lap, the best lap, the best sectors and the theoretical best. Out laps, in laps and laps with a stop are shown but never count as best.
- **Sectors**: three equal sectors to start with. Set 1 to 10, or drag a split on the map.

## Delta

**Show delta** adds three channels to the log:

- **Lap delta**: seconds behind or ahead of the reference lap at the same place on the track.
- **Lap distance**
- **Lap number**

The reference is the best lap, any lap, or a lap of the log you compare with (log B). With log B, the delta does not depend on the offset of log B.

The delta is found by place, not by distance. If the car is more than 30 m off the reference path, the delta is empty until it is back within 15 m. At the closing line it equals the lap time difference. The channels are empty outside full laps. They keep their names (English) and can be plotted, but formulas and filters do not see them. **Hide delta** removes all three.

## Overlay laps

![The lap overlay: a channel of two laps over distance](https://raw.githubusercontent.com/wiki/ClassicMiniDIY/UltraLog/images/ultralog-4-10-lap-overlay.png)

**Overlay laps** draws one channel of two laps of the same log, such as speed or throttle, over the distance round the track. The time between the laps is below. Click a place to put the cursor there.

## Saved tracks

**Save track** keeps the line, the splits and the best lap's path. The next session on the same track is offered them. A log is offered a saved track when 80 percent of its fixes are within 20 m of the path. It is never applied without your choice. Moving a line changes the log at once. The saved track changes only when you press **Save track**.

MCP: `get_laps`.

# Bell Timetable

Self-contained, single-file web pages that show the school's bell schedule, built
to embed in a [Zabbix](https://www.zabbix.com/) dashboard via a **URL widget**.
The schedule logic mirrors the *School Bell Times* Zabbix template.

There are two views:

| Page | URL | What it shows |
|------|-----|---------------|
| **Now** (active) | <https://mckinnonit.github.io/bell-timetable/> | Just the current period and time remaining, with a single striped progress bar. Glanceable, no whole-day view (deliberately — the full day encourages clock-watching). |
| **Ring** | <https://mckinnonit.github.io/bell-timetable/ring.html> | Compact version of *Now*: minutes left inside a ring that empties as the period runs down, plus the next period's start. Blue in class, amber in the last 5 min, green at recess/lunch. |
| **Fill** | <https://mckinnonit.github.io/bell-timetable/fill.html> | Minutes left as the large number, period and next period beside it; a tint showing time left shrinks toward the right edge as the period runs down. Blue in class, amber in the last 5 min, green at recess/lunch. Works down to half-width tiles. |
| **Full day** | <https://mckinnonit.github.io/bell-timetable/timetable.html> | The whole day as a horizontal timeline strip: completed periods filled with diagonal stripes, the current one filling left-to-right, upcoming ones empty. |

The full-day strip is also tagged in git as `fullday-v1`.

## Usage

Everything is computed client-side from the viewing browser's clock — no server,
no API calls. Both pages accept the same URL query parameters:

| Parameter | Values | Default | Effect |
|-----------|--------|---------|--------|
| `theme` | `dark`, `light` | `light` | Colour scheme |
| `schedule` | `STANDARD`, `EARLY_FINISH` | `STANDARD` | Which bell schedule to use (early finish = 2:30 pm end) |

Example: `…/bell-timetable/?theme=dark&schedule=EARLY_FINISH`

Outside teaching hours the pages show *Before school* / *School day finished*, and
on weekends *Weekend — no classes*.

## Embedding in Zabbix

1. Dashboard → **Edit dashboard** → **Add widget** → Type **URL**.
2. Set the URL to whichever view you want (see table above).
3. If the widget is blank, enable script execution: **Administration → General →
   Other → Iframe sandboxing exceptions** → `allow-scripts allow-same-origin`.

## Editing the schedule

Bell times live in the `SCHEDULES` object near the top of the `<script>` block in
each HTML file. Keep both files (and the Zabbix *School Bell Times* template) in
sync so the display and the template never drift apart.

## Notes

- The pages use the **viewing device's local clock**, so ensure the display
  device's time and timezone are correct.
- Each page is fully self-contained (inline CSS + JS, no external requests).

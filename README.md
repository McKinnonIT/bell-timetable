# Bell Timetable

A self-contained, single-file web page that displays the school's daily bell
schedule as a horizontal timeline strip — the current period is highlighted with
a live countdown, and a "now" marker sweeps across the day. Built to embed in a
[Zabbix](https://www.zabbix.com/) dashboard via a **URL widget**, mirroring the
schedule logic in the *School Bell Times* Zabbix template.

## Live page

<https://mckinnonit.github.io/bell-timetable/>

## Usage

Everything is computed client-side from the viewing browser's clock — no server,
no API calls. Behaviour is controlled with URL query parameters:

| Parameter | Values | Default | Effect |
|-----------|--------|---------|--------|
| `theme` | `dark`, `light` | `dark` | Colour scheme |
| `schedule` | `STANDARD`, `EARLY_FINISH` | `STANDARD` | Which bell schedule to use (early finish = 2:30 pm end) |

Example: `https://mckinnonit.github.io/bell-timetable/?theme=light&schedule=EARLY_FINISH`

Outside teaching hours the strip shows *Before school* / *School day finished*,
and on weekends *Weekend — no classes*.

## Embedding in Zabbix

1. Dashboard → **Edit dashboard** → **Add widget** → Type **URL**.
2. Set the URL to the live page above.
3. Size it wide and short (full width, 2–3 rows tall).
4. If the widget is blank, enable script execution: **Administration → General →
   Other → Iframe sandboxing exceptions** → `allow-scripts allow-same-origin`.

## Editing the schedule

Bell times live in the `SCHEDULES` object near the top of the `<script>` block in
[`index.html`](index.html). Keep them in sync with the Zabbix *School Bell Times*
template so the display and the template never drift apart.

## Notes

- The page uses the **viewing device's local clock**, so ensure the display
  device's time and timezone are correct.
- The page is fully self-contained (inline CSS + JS, no external requests).

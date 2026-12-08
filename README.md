# SoT Racing Hub

Permanent home of Sons of Tornachy racing championships.

- `index.html`: current Winter Sprint Series hub, familiar Fall Series tab navigation.
- `seasons/fall-2026/`: complete read-only 16-round Fall championship, including standings, results, donations and prizes.
- `seasons/winter-2026/data.json`: current-season configuration and public race data.
- Root `data.json`: legacy Fall snapshot kept intact for compatibility; not used by the new hub.

## Race Control

The winter data file starts empty. Only publish verified public game data; do not store API keys, passwords, private race links or contact details in this repository.

- `entries`: array of objects containing unique Torn player `id` (string) and `name`.
- `races`: completed or cancelled round records. Each has numeric `round`, `status` ("complete" or "cancelled"), and for completed rounds, `results` with unique driver `id`, `name`, `pos`, `time` and `lap` (seconds), and optional boolean `dnf` / `missed`. Only completed rounds count toward attendance.
- `prizes`: objects with numeric `place`, optional `cash`, and `items` (array of strings).
- `donations`: objects with donor `name`, optional `cash`, and `items` (array of strings).

The hub computes attendance, cumulative scored time, eligible rankings and provisional prize recipients from these inputs. The sixth miss marks a driver DQ; unregistered drivers are excluded from championship scoring. A missing time or unresolved penalty leaves the driver's score pending. Keep the roster fixed once the championship begins; the scoring model applies all completed rounds to each registered driver.

The calendar and +60s missed-event penalty are provisional, crash penalty is unset, and entry fee/prize allocations are not finalized. Confirm the designated issued Class E vehicle model and rules before launch. No automatic exporter or scheduled ingestion is configured by this change; migrate the existing Race Control exporter to the winter data format before using it in live races. Preserve the Fall archive and its data unchanged.

Deploy from the repository's GitHub Pages source after review. For a later championship, archive the current season and update the hub's current-season configuration and link.

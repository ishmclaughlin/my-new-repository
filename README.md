# Spanish women's football clubs — interactive map (2026/27)

A single-page map of every club in the three national divisions of Spanish
women's football for the 2026/27 season: 72 clubs — 16 in Liga F, 14 in Primera
Federación and 42 in Segunda Federación (three groups of 14).

Plain HTML, CSS and JavaScript. No build step, no framework. [Leaflet 1.9.4](https://leafletjs.com/)
is loaded from cdnjs; the basemap is standard OpenStreetMap tiles, darkened with a
CSS filter. No API key is needed. (CARTO's dark basemap now requires a key, so it is not used.)

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole UI — markup, inline CSS and inline JS |
| `clubs.js` | The dataset, a global `const CLUBS = [...]` loaded with a plain `<script>` tag |
| `README.md` | This file |
| `.nojekyll` | Empty; tells GitHub Pages not to run Jekyll |
| `logos/` | Optional crest images referenced by the `logo` field |

To deploy anywhere, copy these files (and `logos/`) to a static host. To run locally,
open `index.html` in a browser (or `python3 -m http.server` and visit `localhost:8000`).

## What it does

- **Filters that compose** — a club is shown only if it passes all of them:
  division, ownership type, its own checkbox in the list, and the free-text
  search (club name or city, accent-insensitive).
- **Division header checkboxes** tick/untick every club in that division and
  show an indeterminate state when only some are ticked.
- **Shortcuts**: "Independents only" and "Reset all filters".
- **Live counts** (`visible/total`) beside every filter and division header.
- **Club list** grouped by division, with Segunda Federación split into Groups
  1–3. Clicking a row zooms to the club and opens its popup.
- **Club badges** on the map: the club's crest if a `logo` is set, otherwise its
  initials. Ring colour = division, larger badges = higher tier, gold halo =
  independent club.
- **Zoom presets**: All Spain, Peninsula, Canaries, Madrid, North, Catalonia,
  Andalusia. The default view is fitted to the bounds of the data, so the
  Canary Islands are always included.

If `clubs.js` (or Leaflet) fails to load, the page shows an explicit error
message instead of an empty map.

## Data schema (`clubs.js`)

One object per club:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `t` | `1` \| `2` \| `3` | yes | Tier: 1 = Liga F, 2 = Primera Federación, 3 = Segunda Federación |
| `grp` | `1` \| `2` \| `3` | tier 3 only | Group number |
| `n` | string | yes | Club name |
| `c` | string | yes | City |
| `s` | string | no | Stadium |
| `cap` | string | no | Capacity (formatted, e.g. `"5,797"`) |
| `own` | `"ind"` \| `"mens"` \| `"res"` | yes | Ownership — see below |
| `lat`, `lon` | number | yes | Home ground, decimal degrees |
| `approx` | `true` | no | Pin is on the city, not the exact ground |
| `note` | string | no | One-line annotation shown in the popup |
| `logo` | string | no | Image URL or relative path (e.g. `"logos/celta.png"`) for the club's crest |

Ownership values:

- `ind` — independent women's club
- `mens` — women's team of a men's club
- `res` — reserve (B/C) team, not eligible for promotion

Breakdown in the current data: 26 independent, 28 men's-club teams, 18 reserve.

## Editing the data

Edit `clubs.js` only — the UI reads everything from `CLUBS` and needs no changes.

- **Add a club**: add an object with at least `t`, `n`, `c`, `own`, `lat`, `lon`
  (and `grp` for tier 3). Counts, list and markers update automatically.
- **Reclassify ownership**: change the club's `own` value. This is the single
  place the classification lives.
- **Add a crest**: set `logo` on the club's record. Use an image you have the
  right to use: most club crests are copyrighted trademarks. Two clubs currently
  use freely licensed crests from Wikimedia Commons, stored in `logos/` (Celta de Vigo, CD Tenerife B);
  the rest fall back to initials. If an image fails to load, the initials show instead.
- **Fix a location**: update `lat`/`lon` and remove `approx:true` once the pin
  is on the actual ground.

Display names and colours for tiers and ownership types are in the `TIERS` and
`OWN` objects at the top of the script in `index.html`; zoom presets are in `PRESETS`.

## Caveats

- **Ownership is an editorial judgement, not an official label.** The borderline
  cases are Cacereño Femenino, CD Getafe Femenino, and the Betis and Rayo
  foundation sides.
- **18 of the 72 clubs are reserve sides that cannot be promoted.** That is a
  structural feature of the Spanish pyramid, not a data error.
- **CD Samper's location is inferred from its group's geography, not confirmed.**
  Its record carries a warning note; verify before relying on it.
- 28 pins are marked `approx` — placed on the city rather than the ground.

## Sources

Club list compiled from the RFEF 2026/27 competition calendars and the Liga F
season record. Map tiles and data © [OpenStreetMap](https://www.openstreetmap.org/copyright)
contributors.

Crests in `logos/`, from Wikimedia Commons under
[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), resized to 120 px:
- `celta-de-vigo.png` — [File:Escudo RC Celta de Vigo.svg](https://commons.wikimedia.org/wiki/File:Escudo_RC_Celta_de_Vigo.svg)
- `cd-tenerife.png` — [File:Escucdt.png](https://commons.wikimedia.org/wiki/File:Escucdt.png) (by Commons user Cd tenerife)

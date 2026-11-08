# Bespa Road Condition Survey App — field capture (Phase 1)

Offline-first web app created by Dr. Kwasi Osafo Ampadu for feeder road condition surveys. It
captures what the crew sees and exports a workbook for the Road BOQ Estimator to price.
**It produces no bill and holds no rates** — pricing, taking-off and the BOQ stay with the
estimator and an engineer.

## Files
| File | What it is |
|---|---|
| `bespa-survey.html` | **The whole app.** One self-contained file, no dependencies, no internet needed. This is the only file with any application logic in it, and the only one to edit. |
| `index.html` | An 858-byte redirect to `bespa-survey.html`, and nothing else. It exists because GitHub Pages answers a bare folder URL with `index.html` alone, and every phone that has already installed the app carries `./` as its start address. Holding no logic, it cannot drift from the app. |
| `manifest.webmanifest` | Lets Android install it to the home screen as an app. |
| `sw.js` | Service worker — caches the app so it opens with no signal. **Its cache name must be bumped whenever the app changes**, or an installed phone keeps serving the copy it already has. |
| `icon.png`, `icon.svg` | Home-screen icon. |

Until 28 October 2026 the app existed twice, as `index.html` and as an identical
`bespa-survey.html`, with the README promising they were "kept identical". Two copies of one
file stay identical only until someone edits one. Collapsed on Dr Ampadu's instruction.

## Putting it on the crews' phones
1. Copy every file in `github_pages/` to any HTTPS address — an intranet server, GitHub Pages, Netlify.
   They must sit in the same folder. **HTTPS is required** for GPS and for offline install.
2. On the phone, open that address in Chrome and choose *Add to Home screen*.
3. Open it once with signal so the service worker caches it. After that it runs offline.

Opening `bespa-survey.html` straight off the phone's storage also works — you lose the
home-screen install and GPS, but capture and export still run.

## Using it
- **Setup** — road identity, Form E treatment rules, Form F constants. A red `!` marks a
  template figure not yet confirmed for this road.
- **Survey** — tap **Start survey**, then for each item tap **Start here** (or pick a value)
  where it begins and **End here** where it stops. The app stamps the chainage and remembers
  the run, so you only ever touch what actually changed. A concrete U-drain or trapezoidal
  drain suppresses the V-ditch on its side for its length, and the ditch resumes by itself
  afterwards. Tap the big chainage at the top of the screen and key in the true value
  whenever you pass a known point — a junction, a culvert, a kilometre post.
- **Points** — culverts, bridges, gullies, turnouts and pitching at the current chainage, with a photo.
  A proposed culvert is chosen as **family → number of cells → size**, and only the sizes
  the estimator prices are offered:

  | Family | Cells | Sizes |
  |---|---|---|
  | Pipe (PC) | 1–3 | 600, 900, 1200, 1500, 1800 mm |
  | Box (BC) | 1–3 | 2×2, 3×2, 3×3, 4×3, 4×4 m (span × rise) |
  | Box (BC) | 4 | 2×2, 3×3, 4×4 m |
  | Box (BC) | 2 | also 3×2.4 m |
  | U-culvert (UC) | 1–3 | 700×900, 900×1200, 1250×1800, 1800×1800 mm |

  A box also needs the water table, because it decides whether the box must be held down
  against flotation. A culvert recorded in any other size (on an older version of the app)
  is flagged on the checks page and refused by the estimator — delete it and record it again
  from the list.
- **To be redesigned** — the first switch on Form A. Turn it on where a stretch is going to the
  Road Design app and off where that stretch ends. It closes any earthworks run at that
  chainage and locks raise, cut-to-widen and fill-to-widen for as long as it is on, because the
  design app measures those. Clearing, drainage, pavement and point items are still surveyed
  normally. The export lists the stretches on a `G_Design` sheet and notes them on Form A;
  that sheet is a note to the estimator and is never pasted into it.
- **Surface** — choose Gravel or Bituminous, then tap **Start here**; tap **End here** where it
  changes. The same two-step as the other items, so a road that changes surface partway is
  recorded as two runs rather than one guess.
- **U-drains** — choose the drain by its **legend**, `U-1` to `U-7`, each labelled with its
  internal width × height: `U-3  600 × 750`. Before 1.7.0 this box took a width in
  centimetres, which could not say whether a 600 drain was 600×600, 600×750 or
  600×900 — three different items at three different rates. A survey that still carries
  a centimetre figure is refused when it is loaded, rather than priced with the drain missing.
- **Centreline** — while the survey is RUNNING and the GPS is locked, the app records the
  road's centre line: one point roughly every 20 m, at exactly the moments the chainage
  advances. If the chainage is counting, the line is being drawn, and the GPS status line
  shows how many points are held. It costs no extra battery — the fixes were already being
  taken to measure the chainage.
- **Export** — checks, then the survey workbook, the raw data, and the centreline as a
  `.kml` for Google Earth or QGIS: the line itself, a marker every 500 m so a chainage can
  be found on the map, and a pin for every culvert, bridge and gully that had a fix when it
  was recorded.
- **Long roads** — each form in the estimator holds 200 rows, and its line diagram covers
  20 km. The checks warn when any form reaches 180 rows or the road passes 20 km, and the
  workbook is not exported above 200 rows. Survey a long road in sections: end the survey
  at a chainage and start a new one for the rest. (The raw data can still be saved as a
  backup.)

Chainages are **metres**. 8 km is 8000.

### About the altitude
Each centreline point keeps the phone's altitude where it has one, and the `.kml` carries it
— but the line is drawn **clamped to the ground**, and the altitude must not be used as a
level. Three reasons: a phone's vertical error runs two to three times its horizontal one,
because every satellite is above you and there is nothing below the horizon to balance the
solution; the figure is often missing altogether when the phone positions itself from wifi
rather than satellites; and it is height above the WGS84 *ellipsoid*, not above sea level.
Ghana sits in the Gulf of Guinea geoid low, so these readings are low by a systematic bias
that averaging cannot remove. It is captured because data not captured cannot be recovered
later. Elevations for design come from the DTM.

## Pricing a survey
**Upload the exported workbook (or the `.json`) to your Road BOQ Estimator web app** — the
address your organisation gave you. It is priced there and checked by two engines. A survey
the estimator cannot price correctly — a culvert size it has no rates for, more than 200 rows
on a form, or a U-drain recorded as a width — is refused with a sentence saying what to fix,
never priced short.

### On the desktop instead
Open the exported workbook and `AOK_Master_Estimator_2026_V2.xlsx` side by side. For each of
`A_Corridor`, `B_Drainage`, `C_Pavement` and `D_Points`, copy the data block from row 5 down
and paste it into the same sheet of the estimator at row 5. Do the same for `E_Rules`
(rows 5-9) and the Value column of `F_Road_Data`. Type the road identity on `00_Project` —
the length is measured for you. Then read `90_Checks`.

The exported file also works unchanged with `field_to_stations.py`.

## Version
App 1.7.1, export schema **3**, service worker `bespa-survey-v15`.

1.7.1 (8 November 2026) did not change the export's shape, so the schema stays 3. Culvert
sizes now come from the priced list, long roads are warned about and refused, the hand-over
text puts uploading first, and the count of flagged constants on the export page is counted
rather than typed. The estimator moved to 1.7.1 in the same release — the two are compared
for equality — and from then it refuses an unpriced culvert size or a form longer than 200
rows. Before that, a workbook longer than 200 rows was read only to its 200th row.

Two changes went into 1.7.0 and they are declared differently, on purpose.

The **U-drain legend** did not change the export's *shape* — `udL`/`udR` still carry one
value — so it needs no schema number: the value is now a legend rather than a size, and a
legend is unmistakable on sight. The service checks the value, not the version.

The **centreline** did change the shape: a `track` array, and a position on each point
feature. That is declared as shape 3, and the estimator was widened to read `(1, 2, 3)` in
the same parcel. **The app and the service must therefore deploy together** — an app
exporting shape 3 into a service that reads `(1, 2)` is refused outright, by design.

## Proof it is faithful
The Osubeng example survey captured in this app exports to a workbook that, pasted into the
estimator, reproduces the station schedule cell for cell, and both engines — the workbook
recalculated by LibreOffice and the Python port — price it to the same figure. The
differential proves every ported layer, not just the total.

The acceptance road prices to **GH¢17,130,656.69**, with both engines agreeing, since the box
culvert bar table was corrected on 2 November 2026. A figure written here goes stale the day
the master changes; the estimator's own tests are what check it.

## Storage
Everything lives in the phone's own storage until exported. Clearing the browser's site data
erases it. Export at the end of every survey day.

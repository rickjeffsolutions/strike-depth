# CHANGELOG

All notable changes to StrikeDepth will be documented here.

---

## [2.4.1] - 2026-04-18

- Hotfix for 811 compliance report export crashing when a permit had no associated GPS strike coordinate on record (#1337) — this was causing the whole batch to fail silently, which is not great
- Fixed subrogation packet PDF layout breaking on claims with more than three utility company parties involved
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Overhauled the liability split calculator to handle joint-trench scenarios where multiple utilities occupy the same corridor; the old logic was basically wrong in these cases (#892)
- Utility map ingestion now supports ESRI Shapefile format in addition to KML — this was the number one support request by a wide margin
- Improved how pre-population works when dig permit data comes in with mismatched CRS projections; strikes were occasionally being plotted a few hundred feet off from the actual coordinates
- Performance improvements

---

## [2.3.2] - 2025-12-11

- Damage billing module now correctly applies the NUCA unit cost schedule for conduit repairs instead of defaulting to bare materials cost (#441); affected invoices can be regenerated from the claims detail page
- Insurance carrier field in the subrogation workflow now persists correctly across tab switches — it was getting wiped any time you clicked over to the permit history panel, which I somehow didn't catch until a user reported it
- Minor fixes

---

## [2.3.0] - 2025-10-29

- Initial release of the bulk permit import tool — drop in a CSV export from your state 811 center and StrikeDepth will pre-populate the full claims queue; tested against TX811 and OHIO811 formats, others probably work
- Added dashboard filter for claim status (open / pending insurer / closed) because the unfiltered view was becoming unusable for contractors running more than a dozen active claims
- Contractor liability split now factors in positive response compliance window data when it's available in the permit record; this changes the suggested split on roughly 15-20% of claims so worth reviewing anything currently in draft
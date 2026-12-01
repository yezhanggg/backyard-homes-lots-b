# Backyard Homes PA: lot data

Lot records and parcel tiles for the Testing mode of Backyard Homes PA. The app reads these files over the web.
Nothing here runs. This repository only serves files through GitHub Pages.

Not legal advice. Not a zoning determination. Not a survey. Parcel lines come from public records and are not
survey lines. Check every answer with the city before you build.

## What is here

| Place | Data version | Built | Lots | Tracts | Inputs (date) | Rules checked on | Size |
|---|---|---|---|---|---|---|---|
| Montgomery_County | `montgomery_county-20261129-127d7bd7d7` | 2026-11-29 | 176,161 | 168 | lots 2026-11-29, buildings 2026-11-29, streets 2026-11-29 | 2026-11-10, 2026-11-11, 2026-11-13, 2026-11-14, 2026-11-15, 2026-11-16, 2026-11-26, 2026-11-28, 2026-11-29 | 292 MB |
| Delaware_County | `delaware_county-20261129-3b5f8b922f` | 2026-11-29 | 107,648 | 108 | lots 2026-11-29, buildings 2026-11-29, streets 2026-11-29 | 2026-11-10, 2026-11-11, 2026-11-12, 2026-11-13, 2026-11-14, 2026-11-15, 2026-11-16, 2026-11-17, 2026-11-18, 2026-11-26, 2026-11-28, 2026-11-29 | 174 MB |
| Lancaster_County | `lancaster_county-20261129-fab62bcb54` | 2026-11-29 | 70,602 | 66 | lots 2026-11-29, buildings 2026-11-29, streets 2026-11-29 | 2026-11-10, 2026-11-11, 2026-11-13, 2026-11-14, 2026-11-17, 2026-11-26, 2026-11-28, 2026-11-29 | 155 MB |
| York_County | `york_county-20261129-3784b59a8e` | 2026-11-29 | 59,150 | 70 | lots 2026-11-29, buildings 2026-11-29, streets 2026-11-29 | 2026-11-10, 2026-11-11, 2026-11-12, 2026-11-13, 2026-11-14, 2026-11-15, 2026-11-17, 2026-11-18, 2026-11-28, 2026-11-29 | 143 MB |
| Northampton_County | `northampton_county-20261129-0f81677d82` | 2026-11-29 | 37,167 | 38 | lots 2026-11-29, buildings 2026-11-29, streets 2026-11-29 | 2026-11-10, 2026-11-13, 2026-11-14, 2026-11-16, 2026-11-17, 2026-11-26, 2026-11-28 | 111 MB |

```
lots/<place>/manifest.json            data version, build date, counts
lots/<place>/stats.json               city-wide shares per scenario
lots/<place>/lot_tract.json.gz        lot id to census tract (gzip JSON)
lots/<place>/detail/<GEOID>.json.gz   lot records of one census tract (gzip JSON, packed: see below)
lots/<place>/detail/<GEOID>.geom.json.gz   geometry of a large tract, split out
lots/<place>/tiles/parcels.pmtiles    parcel outlines, read by byte range
lots/<place>/tiles/lots.pmtiles       the same outlines with each lot's answer per scenario and unit type
lots/<place>/tiles/overview.pmtiles   grid squares where there are lots, for the zoomed-out map
lots/<place>/tiles/terrain.pmtiles    ground heights (Terrarium PNG tiles, zoom 10 to 15 or 16, see the file header) for the 3D map
lots/<place>/addresses/index.json.gz  street names of the place, for the address search of the assistant
lots/<place>/addresses/shards/<key>.json.gz   house number, lot id, tract and town of each lot on the streets that start with <key>
```

The `.json.gz` files are served as plain gzip bytes. The app decompresses them in the browser.

The tract files are packed (`"pack": "pack1"`): a scenario, or a part of one, that is the same as an earlier
scenario is stored as `{"$same": "<scenario>"}`, and the long `quality` values are stored once per file in `shared`
and referred to as `{"$ref": i}`. `tools/pack_lots.py` in the app repository packs and unpacks them.

Each record holds the lot outline, the address, buildings, land cover, zoning, the rules per scenario, the fit
result and a few public facts about the house (year built, living area, stories, ZIP code). No owner names. No
mailing addresses. No assessed values and no sale dates or prices: those stay out of the published files.

## Sources

- Philadelphia: City of Philadelphia layers on OpenDataPhilly and the city ArcGIS services (parcels, OPA, footprints,
  zoning, overlays, historic, flood, steep slope, streets). Philadelphia Land Cover 2018 (University of Vermont with
  the City of Philadelphia). OpenStreetMap service roads.
- Pittsburgh: Allegheny County layers via PASDA (parcels, roof outlines, street centerlines). City of Pittsburgh
  ArcGIS Online layers (zoning, overlays, historic, steep slope, landslide prone). Allegheny County property
  assessments (WPRDC). Microsoft Global ML Building Footprints. High resolution land cover for Pittsburgh watersheds
  2019 (University of Vermont).
- Allentown: City of Allentown GIS services (parcels with land use, tax parcel use code, units and ZIP, Zone
  Allentown zoning per parcel, zoning overlays, historic districts, building outlines, street centerlines with
  cartway widths, the A, B and C street designation of the zoning map). Microsoft Global ML Building Footprints for
  outlines the city layer misses. USGS 3DEP 1 m DEM.
- Chester County (14 towns: West Chester, Phoenixville, West Vincent, Malvern, East Brandywine, North Coventry, East
  Coventry, Honey Brook, Schuylkill, West Caln, West Goshen, East Goshen, Westtown, East Nottingham): Chester County GIS layers on
  ArcGIS Online (parcels with the land use code, the compiled municipal zoning, road centerlines, municipal
  boundaries). DVRPC 2015 building footprints with estimated heights. Microsoft Global ML Building Footprints for
  outlines the 2015 set misses. Census 2020 ZIP Code Tabulation Areas.
- Centre County (College Township, State College): Centre County GIS OpenData service (parcels with living area, address points,
  the unofficial combined zoning layer, buildings with heights, road centerlines). Microsoft Global ML Building
  Footprints for outlines the county layer misses.
- Montgomery County (24 towns): Montgomery County GIS (parcels, the Board of Assessment land table for land use,
  living units and property ZIP, the aggregated municipal zoning, street centerlines). Microsoft Global ML Building
  Footprints with DVRPC 2015 heights. Census 2020 ZIP Code Tabulation Areas.
- Dauphin County (Harrisburg, Lower Paxton, Swatara): Dauphin County open data (parcels, buildings, streets), City of
  Harrisburg zoning and historic districts, Lower Paxton and Swatara zoning layers. Microsoft footprints.
- Erie County (Erie city): Erie County GIS (parcels, address points, road centerlines), City of Erie zoning (2023).
  Microsoft footprints, OpenStreetMap alleys.
- Lancaster County (11 towns): Lancaster County GIS (parcels, compiled zoning and overlays, buildings, road
  centerlines), City of Lancaster historic districts. Microsoft footprints.
- Cumberland County (Upper Allen, Lower Allen, Camp Hill): Cumberland County GIS (parcels, zoning per town, road
  centerlines). Microsoft footprints.
- Northampton County (Bethlehem's Northampton part, Easton, Bethlehem Township, Lower Saucon, Wilson): county parcels
  with the assessment table via City of Bethlehem GIS, Bethlehem and Easton zoning, LVPC regional zoning. Microsoft
  footprints, OpenStreetMap alleys.
- Bucks County (8 towns): Bucks County GIS (parcels, the Planning Commission's compiled zoning, address points, road
  centerlines). Microsoft footprints with DVRPC 2015 heights, OpenStreetMap alleys.
- York County (7 towns): York County Planning Commission open data (parcels, zoning, buildings, road centerlines).
  Microsoft footprints, OpenStreetMap alleys.
- Delaware County (19 towns): Delaware County GIS (parcels, compiled zoning, road centerlines, ZIP areas), DVRPC
  Land Use 2023. Microsoft footprints with DVRPC 2015 heights, OpenStreetMap alleys. No assessor data.
- Ground heights (all places): USGS 3DEP 1 m DEM, public domain. Used for the slope numbers and the terrain tiles.
- All places: US Census TIGER 2020 tracts. HUD Small Area Fair Market Rents. FEMA National Flood Hazard Layer.
- Rules: city zoning codes and state bills, each cited with its link and the date it was checked.

## Licence notes

These notes repeat what the providers state. They are not legal advice.

- Some city and county layers have no stated licence. The Allegheny County layers on PASDA state no licence and say
  "informational purposes only". The City of Pittsburgh layers state no licence (WPRDC lists "License not
  specified"). The City of Philadelphia License says free public use and keeps all rights, but does not say whether
  copies may be republished. The City of Allentown layers state no licence (copyright text "City GIS"). The Chester
  County, DVRPC and Centre County layers state no licence. Montgomery County says its zoning layer is "a free and open
  resource".
  Republishing these derived files may need the provider's permission. Ask the provider.
- Dauphin County data is under the Dauphin County General Public License: use and derived works are allowed if they
  carry the same terms, and discrepancies found must be reported to the county within 10 days.
- Bucks County data: not for commercial use or resale. Cumberland County data: any resale is prohibited.
- Lancaster County GIS states no licence and calls its data "educational/demonstration purposes only". York County
  Planning Commission data is for reference only, not a survey. Erie, Delaware and Northampton (via City of Bethlehem)
  layers state no licence.
- Microsoft building footprints and OpenStreetMap are under the ODbL. The outlines of every place except Philadelphia
  use Microsoft footprints in whole or in part. The Pittsburgh, Allentown, Chester County and
  Centre County building outlines mix county, city or regional and Microsoft outlines, the Montgomery County outlines
  are Microsoft's, and the Philadelphia alleys use OpenStreetMap. Data derived from them is shared under the ODbL:
  © Microsoft, © OpenStreetMap contributors.
- Allegheny County property assessments are CC0. Owner and mailing columns were dropped at download.
- Census, FEMA and other federal data are US government works.
- The full table is in `docs/LICENSES.md` of the app repository.

## Updating

Rebuilt from the lot build with `tools/publish_lots.sh` in the app repository. See `docs/HOSTING.md` there.

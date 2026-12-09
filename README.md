# Guernsey — OpenStreetMap places and cities

The named places and the cities of **Guernsey** (GG), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 4,998 places in 1 part(s) of this repository
- 60 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **2 towns** and 58 smaller settlements, 60 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Saint Anne | town | 49.7144 | -2.2052 |
| St Peter Port | town | 49.4568 | -2.5390 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.

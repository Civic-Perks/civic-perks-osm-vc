# Saint Vincent and the Grenadines — OpenStreetMap places and cities

The named places and the cities of **Saint Vincent and the Grenadines** (VC), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 2,675 places in 1 part(s) of this repository
- 115 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **16 towns** and 99 smaller settlements, 115 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Arnos Vale | town | 13.1417 | -61.2139 |
| Ashton | town | 12.5954 | -61.4352 |
| Barrouallie | town | 13.2372 | -61.2724 |
| Biabou | town | 13.1957 | -61.1387 |
| Calliaqua | town | 13.1328 | -61.1950 |
| Charlestown | town | 12.7012 | -61.3320 |
| Chateaubelair | town | 13.2896 | -61.2414 |
| Clifton | town | 12.5962 | -61.4182 |
| Colonarie | town | 13.2399 | -61.1176 |
| Dovers | town | 12.8899 | -61.1840 |
| Georgetown | town | 13.2874 | -61.1172 |
| Kingstown | town | 13.1562 | -61.2280 |
| Layou | town | 13.2046 | -61.2683 |
| Mesopotamia | town | 13.1670 | -61.1668 |
| Port Elizabeth | town | 13.0113 | -61.2353 |
| Vermont | town | 13.2011 | -61.2313 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.

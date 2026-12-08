# Ivory Coast — OpenStreetMap places and cities

The named places and the cities of **Ivory Coast** (CI), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 52,117 places in 5 part(s) of this repository
- 11,639 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **29 cities**, **156 towns** and 11,454 smaller settlements, 11,639 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Abengourou | city | 6.7269 | -3.4968 |
| Abidjan | city | 5.3204 | -4.0161 |
| Adzopé | city | 6.1058 | -3.8640 |
| Agboville | city | 5.9307 | -4.2131 |
| Anyama | city | 5.4961 | -4.0512 |
| Bingerville | city | 5.3578 | -3.8886 |
| Bondoukou | city | 8.0398 | -2.7984 |
| Bouaflé | city | 6.9802 | -5.7458 |
| Bouaké | city | 7.6890 | -5.0284 |
| Dabou | city | 5.3240 | -4.3723 |
| Daloa | city | 6.8869 | -6.4530 |
| Danané | city | 7.2631 | -8.1546 |
| Divo | city | 5.8405 | -5.3549 |
| Duékoué | city | 6.7453 | -7.3433 |
| Ferkéssédougou | city | 9.5940 | -5.1976 |
| Gagnoa | city | 6.1335 | -5.9511 |
| Grand-Bassam | city | 5.2129 | -3.7432 |
| Guiglo | city | 6.5491 | -7.4960 |
| Issia | city | 6.4878 | -6.5888 |
| Korhogo | city | 9.4581 | -5.6316 |
| Lakota | city | 5.8511 | -5.6828 |
| Man | city | 7.4103 | -7.5504 |
| Méagui | city | 5.4039 | -6.5552 |
| Oumé | city | 6.3824 | -5.4176 |
| San-Pédro | city | 4.7590 | -6.6464 |
| Sinfra | city | 6.6167 | -5.9089 |
| Soubré | city | 5.7850 | -6.5933 |
| Vavoua | city | 7.3793 | -6.4797 |
| Yamoussoukro | city | 6.8200 | -5.2776 |
| Aboisso | town | 5.4675 | -3.2066 |
| Adiaké | town | 5.2868 | -3.3020 |
| Agnibilékrou | town | 7.1280 | -3.2015 |
| Akoupé | town | 6.3815 | -3.8859 |
| Alépé | town | 5.4966 | -3.6639 |
| Aniassué | town | 6.6554 | -3.6819 |
| Aprompronou | town | 7.0013 | -3.3604 |
| Assinie-Mafia | town | 5.1351 | -3.2917 |
| Attinguié | town | 5.4674 | -4.1855 |
| Attiégouakro | town | 6.7760 | -5.1178 |
| Ayamé | town | 5.6060 | -3.1572 |
| Babianiha | town | 7.2857 | -2.9686 |
| Banabo | town | 6.7021 | -4.2905 |
| Bangolo | town | 7.0119 | -7.4868 |
| Belleville | town | 6.8754 | -6.8494 |
| Bettié | town | 6.0754 | -3.4096 |
| Biankouma | town | 7.7383 | -7.6128 |
| Bin-Houyé | town | 6.7829 | -8.3164 |
| Blapleu | town | 7.6393 | -7.7379 |
| Bloléquin | town | 6.5705 | -8.0033 |
| Bocanda | town | 7.0631 | -4.4973 |
| Bodo | town | 5.9080 | -4.6846 |
| Bongouanou | town | 6.6475 | -4.2047 |
| Bonon | town | 6.9269 | -6.0443 |
| Bonoua | town | 5.2737 | -3.5967 |
| Bonoufla | town | 7.1272 | -6.4770 |
| Botro | town | 7.8525 | -5.3104 |
| Bouna | town | 9.2687 | -2.9990 |
| Boundiali | town | 9.5232 | -6.4820 |
| Boussoukoula | town | 9.8349 | -3.0880 |
| Buyo | town | 6.2507 | -7.0057 |

The other 125 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.

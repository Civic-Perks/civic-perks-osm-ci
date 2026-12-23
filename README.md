# Ivory Coast — OpenStreetMap places and cities

The named places and the cities of **Ivory Coast** (CI), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 94,044 places in 8 part(s) of this repository
- 11,652 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 8,305 transport stops and 1,257 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **29 cities**, **156 towns** and 11,467 smaller settlements, 11,652 rows in all:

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
| Béoumi | town | 7.6745 | -5.5827 |
| Céchi | town | 6.2462 | -4.4209 |
| Dabakala | town | 8.3632 | -4.4285 |
| Dadiesso | town | 5.5031 | -2.8304 |
| Dahiri | town | 5.2832 | -5.5258 |
| Dania | town | 7.1524 | -6.8416 |
| Daoukro | town | 7.0579 | -3.9661 |
| Diabo | town | 7.7881 | -5.1710 |
| Diafla | town | 7.4213 | -6.8670 |
| Didiévi | town | 7.1287 | -4.8980 |
| Dimbokro | town | 6.6494 | -4.7041 |
| Diégonéfla | town | 6.2845 | -5.5764 |
| Doba | town | 5.2009 | -6.8309 |
| Dogbo | town | 4.9419 | -7.0436 |
| Doropo | town | 9.8095 | -3.3459 |
| Doukouya | town | 6.4261 | -5.5590 |
| Elubo | town | 5.2889 | -2.7725 |
| Foumbolo | town | 8.6421 | -4.6477 |
| Fresco | town | 5.1042 | -5.5861 |
| Fronan | town | 8.2115 | -5.1303 |
| Gabiadji | town | 5.0201 | -6.5589 |
| Gadouan | town | 6.6754 | -6.1542 |
| Gbolouville | town | 5.7914 | -4.6641 |
| Gohitafla | town | 7.4906 | -5.8800 |
| Gomon | town | 5.7242 | -4.4395 |
| Gonaté | town | 6.9012 | -6.2437 |
| Goudi | town | 6.1222 | -5.1031 |
| Gouéya | town | 10.3126 | -6.9350 |
| Grand-Béréby | town | 4.6508 | -6.9247 |
| Grand-Lahou | town | 5.2503 | -5.0024 |
| Grand-Zattry | town | 6.1189 | -6.5383 |
| Grosso (Ancien Prozi) | town | 7.6716 | -6.9685 |
| Guibéroua | town | 6.2389 | -6.1713 |
| Guitry | town | 5.5191 | -5.2401 |
| Guépahouo | town | 6.4727 | -5.7062 |
| Guéyo | town | 5.6900 | -6.0710 |
| Half Assini | town | 5.0514 | -2.8852 |
| Hermankono Garo | town | 5.9269 | -5.0197 |
| Hiré | town | 6.1864 | -5.2960 |
| Hélintira | town | 9.9086 | -3.8875 |
| Iboguhé | town | 6.5481 | -6.8442 |
| Jacqueville | town | 5.2077 | -4.4195 |
| Jaway Wharf | town | 5.0863 | -2.9412 |
| Kadarvogo | town | 10.3109 | -5.2349 |
| Kahin-Zarabaon | town | 6.9136 | -7.6319 |
| Kani | town | 8.4772 | -6.6033 |
| Kaniasso | town | 9.8147 | -7.5111 |
| Katiola | town | 8.1404 | -5.1022 |
| Kong | town | 9.1487 | -4.6106 |
| Kononfla | town | 6.6514 | -5.6055 |
| Kossou | town | 7.0023 | -5.4802 |
| Kouassi-Kouassikro | town | 7.3414 | -4.6771 |
| Kouibly | town | 7.2568 | -7.2354 |
| Koun-Fao | town | 7.4880 | -3.2517 |
| Kouto | town | 9.8927 | -6.4128 |
| Krinjabo | town | 5.3961 | -3.2122 |
| Lataha | town | 9.5666 | -5.5911 |
| Lessiri | town | 5.9097 | -6.4892 |
| Lolobo | town | 6.9578 | -5.2657 |
| Madinani | town | 9.6104 | -6.9431 |
| Mankono | town | 8.0577 | -6.1898 |
| Minignan | town | 9.9986 | -7.8361 |
| Minoré | town | 7.4867 | -6.7881 |
| Moussue | town | 5.5632 | -2.7892 |
| M’Batto | town | 6.4695 | -4.3586 |
| M’Bengué | town | 10.0011 | -5.9007 |
| Napié | town | 9.2915 | -5.5903 |
| Nassian | town | 8.4524 | -3.4721 |
| New Town | town | 5.0912 | -3.0972 |
| Niakaramandougou | town | 8.6607 | -5.2894 |
| Niellé | town | 10.1979 | -5.6249 |
| Niéméné | town | 8.4543 | -4.6887 |
| Nkrankwanta | town | 7.0257 | -3.0442 |
| Noé | town | 5.2904 | -2.7944 |
| Nyameasa | town | 5.4611 | -2.8878 |
| N’Douci | town | 5.8651 | -4.7631 |
| Odienné | town | 9.5044 | -7.5619 |
| Okrouyo | town | 5.7656 | -6.4080 |
| Oseikojokrom | town | 6.6631 | -3.2348 |
| Ouangolodougou | town | 9.9663 | -5.1499 |
| Ouragahio | town | 6.3084 | -5.9312 |
| Prikro | town | 7.6471 | -3.9973 |
| Rubino | town | 6.0718 | -4.3075 |
| Sago | town | 5.2671 | -5.9166 |
| Sakassou | town | 7.4535 | -5.2923 |
| Samatiguila | town | 9.8184 | -7.5615 |
| Sampa | town | 7.9472 | -2.6949 |
| Sassandra | town | 4.9490 | -6.0922 |
| Saïoua | town | 6.4873 | -6.2762 |
| Siempurgo | town | 9.5208 | -6.1937 |
| Sifié | town | 7.9839 | -6.9273 |
| Sikensi | town | 5.6714 | -4.5752 |
| Sinématiali | town | 9.5841 | -5.3840 |
| Sipilou | town | 7.8630 | -8.1033 |
| Songon | town | 5.3249 | -4.2517 |
| Séguéla | town | 7.9614 | -6.6702 |
| Séitifla | town | 7.4404 | -6.7182 |
| Taabo | town | 6.2669 | -5.0700 |
| Tabou | town | 4.4163 | -7.3559 |
| Tafiré | town | 9.0661 | -5.1647 |
| Tafiré | town | 9.0715 | -5.1638 |
| Tafiré | town | 9.0805 | -5.1689 |
| Tafiré | town | 9.0835 | -5.1542 |
| Tanda | town | 7.8037 | -3.1673 |
| Taï | town | 5.8755 | -7.4563 |
| Tengréla | town | 10.4808 | -6.4084 |
| Tiassalé | town | 5.8956 | -4.8251 |
| Tié-N’Diékro | town | 7.4274 | -4.7652 |
| Tiébissou | town | 7.1581 | -5.2256 |
| Tiéme | town | 9.5432 | -7.3177 |
| Tiéningboué | town | 8.1786 | -5.7221 |
| Tortiya | town | 8.7711 | -5.6869 |
| Touba | town | 8.2841 | -7.6818 |
| Touih | town | 5.2601 | -6.5330 |
| Toulépleu | town | 6.5809 | -8.4150 |
| Toumodi | town | 6.5602 | -5.0161 |
| Transua | town | 7.5495 | -3.0137 |
| Vaafla | town | 7.4150 | -6.6475 |
| Vaou | town | 7.4431 | -6.9915 |
| Yakassé-Attobrou | town | 6.1825 | -3.6512 |
| Yakassé-Féyassé | town | 6.9601 | -3.4120 |
| Yawmatwa | town | 6.7657 | -3.1885 |
| Zagné | town | 6.2130 | -7.4861 |
| Zouan-Hounien | town | 6.9198 | -8.2089 |
| Zuénoula | town | 7.4280 | -6.0500 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.

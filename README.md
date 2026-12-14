geocoder-data
======

events_norway_poi.xml
-------
Based on the festival poi netex from kakka in GCS (`gs://ror-kakka-prd/tiamat/geocoder/festival_poi_netex.zip`) and
stored here for easy access from the [geocoder import config](https://github.com/entur/geocoder/blob/main/photon/import/config/sources-prod.conf).

country-boundaries.osm
--------
Originally imported from https://josm.openstreetmap.de/export/HEAD/josm/trunk/resources/data/boundaries.osm

Manually edited with JOSM to improve border accuracy. The land borders between Norway, Sweden,
Finland, Russia and Denmark-Germany were later replaced with OSM's, simplified to 50 m (25 m for
Norway-Russia); they are within about 70 m of OSM.

Converting to `.geojson`:
```
osmium export country-boundaries.osm -o country-boundaries.geojson
```
Converting to `.ser` (for [countryboundaries](https://github.com/westnordost/countryboundaries), which is used in the [geocoder Geo class](https://github.com/entur/geocoder/blob/main/common/src/main/kotlin/no/entur/geocoder/common/Geo.kt#L81)):
```
git clone https://github.com/westnordost/countryboundaries
cd countryboundaries/generator
../gradlew build
java -jar build/libs/generator-all.jar path/to/country-boundaries.osm 60 30
```

License
-------
`country-boundaries.osm` is derived from OpenStreetMap data and is licensed under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/),
© OpenStreetMap contributors.

The other files are licensed under the Creative Commons Attribution 4.0 International
License (CC BY 4.0). See [LICENSE.txt](LICENSE.txt).

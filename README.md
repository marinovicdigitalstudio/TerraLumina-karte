# Terra Lumina – karte država

Paketi oštrih karata država za igru **Terra Lumina** (Istraživač). Igra ih preuzima tek kad igrač prvi put odabere državu.
Datoteke su u izdanjima (Releases), npr. `karta_hr.pck`.

Map packs for the game Terra Lumina (Explorer mode), downloaded on demand.

## Izvori i licence / Sources and licences

- Relief and elevation: **Terrain Tiles** (Mapzen, AWS Open Data); sources include SRTM, GMTED, ETOPO1 and EU-DEM (produced using Copernicus data and information funded by the European Union).
- Coastline: **© OpenStreetMap contributors**, ODbL 1.0 (openstreetmap.org/copyright), via osmdata.openstreetmap.de simplified land polygons.
- Lakes: **Natural Earth** 1:10m, public domain.

The rendered maps are derived works; the coastline-derived parts are available under the ODbL.

## Podaci izvedeni iz OpenStreetMapa / Data derived from OpenStreetMap (ODbL)

Mapa `odbl/` sadrži podatke iz OpenStreetMapa koje igra koristi, u obliku u kojem su u igri:

- `odbl/regije_hr.json` – granice hrvatskih županija (OSM admin_level=4, ISO3166-2 HR-*), pojednostavljene.
- `odbl/granice_drzave.json` – kopnene državne granice (OSM admin_level=2, bez morskih granica), pojednostavljene.

The folder `odbl/` contains the OpenStreetMap-derived data used in the game, in the form used by the game:
simplified Croatian county boundaries and simplified land borders between countries.

© OpenStreetMap contributors. These derived databases are made available under the
Open Database License (ODbL) 1.0: https://opendatacommons.org/licenses/odbl/1-0/ ·
https://www.openstreetmap.org/copyright

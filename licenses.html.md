# Licences and credits | WindNext

Source: https://windnext.energy/licenses.html

> Data and software credits for windnext.energy: OpenStreetMap, Copernicus, Global Wind Atlas, Leaflet.

Legal

# Licences and credits

Data sources and open-source software used on this website and the wind farm map.

Published 16 October 2026 · Last updated: 16 October 2026

This website uses open data and open-source software. We thank everyone who makes them available. This page lists every third-party component in the website files and the data behind the wind farm map, with its licence.

## Data

### OpenStreetMap

Wind farm locations and names on the map, and region names for wind farms without a published name (OpenStreetMap Nominatim), come from OpenStreetMap. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/).

The WindNext public site list (assets/windnext_public_sites.geojson) is derived in part from OpenStreetMap data, so the ODbL also applies to the OpenStreetMap part of that list. Wind farm data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The wind farm data is available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

### Global Energy Monitor

Names and operators of the wind farms in Türkiye and Morocco on the map come from the [Global Wind Power Tracker](https://globalenergymonitor.org/projects/global-wind-power-tracker/) by Global Energy Monitor, available under the Creative Commons Attribution 4.0 International licence ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

### GeoNames

Some mountain names on the ridge maps come from [GeoNames](https://www.geonames.org), available under the Creative Commons Attribution 4.0 International licence ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The names are adapted: some are transliterated or shortened.

### Base map tiles

The base map on the wind farm map uses raster tiles from MapTiler (MapTiler AG, Switzerland), style "Landscape". © [MapTiler](https://www.maptiler.com/copyright/) © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

### Copernicus DEM (terrain)

The ridge and terrain analysis uses the Copernicus DEM GLO-30 and GLO-90. Produced using Copernicus WorldDEM-30 and WorldDEM-90 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved. [doi.org/10.5270/ESA-c5d3d65](https://doi.org/10.5270/ESA-c5d3d65)

### ERA5 (wind climate)

Contains modified Copernicus Climate Change Service information 2026. Neither the European Commission nor ECMWF is responsible for any use that may be made of the Copernicus information or data it contains. Data: Hersbach, H. et al. (2023): ERA5 hourly data on single levels from 1940 to present. Copernicus Climate Change Service (C3S) Climate Data Store (CDS), [doi.org/10.24381/cds.adbb2d47](https://doi.org/10.24381/cds.adbb2d47). Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Open-Meteo

ERA5 time series and Copernicus GLO-90 elevations were read through Open-Meteo ([open-meteo.com](https://open-meteo.com)), data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Global Wind Atlas

Mean wind speeds from the Global Wind Atlas v4, a free, web-based application developed, owned and operated by the Technical University of Denmark (DTU), released in partnership with the World Bank Group, using data provided by Vortex and funding provided by the Energy Sector Management Assistance Program (ESMAP). [globalwindatlas.info](https://globalwindatlas.info), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

### Other figures

The household equivalent on the map uses 3.6 MWh of electricity per household per year, the EU average per dwelling from ODYSSEE-MURE. Sources quoted on the home page (US Department of Justice, franceinfo, BNatSchG §45b) are cited for information only.

All WindNext estimates are our own calculations based on this data. The data providers do not endorse them. See [Terms of use](https://windnext.energy/terms.html).

## Software

| Component | Version | Use | Licence |
| --- | --- | --- | --- |
| [Leaflet](https://leafletjs.com) | 1.9.4 | Interactive map (assets/vendor/leaflet, incl. marker and layer images) | BSD 2-Clause |
| [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster) | 1.5.3 | Grouping wind farms into clusters (assets/vendor/markercluster) | MIT |

**Leaflet licence (BSD 2-Clause)**

```
BSD 2-Clause License

Copyright (c) 2010-2023, Volodymyr Agafonkin
Copyright (c) 2010-2011, CloudMade
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

**Leaflet.markercluster licence (MIT)**

```
Copyright 2012 David Leaver

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

The rest of the website code, the icons and the diagrams are made by WindNext.

## Fonts

| Font | Copyright | Licence |
| --- | --- | --- |
| Montserrat | Copyright 2024 The Montserrat.Git Project Authors ([github.com/JulietaUla/Montserrat](https://github.com/JulietaUla/Montserrat)) | [SIL Open Font License 1.1](https://openfontlicense.org) |
| Inter | Copyright 2020 The Inter Project Authors ([github.com/rsms/inter](https://github.com/rsms/inter)) |

The fonts are hosted on our own server as woff2 files (Latin and Latin Extended subsets, taken from Google Fonts) in assets/fonts/, together with their full licence texts: [OFL-Montserrat.txt](https://windnext.energy/assets/fonts/OFL-Montserrat.txt) and [OFL-Inter.txt](https://windnext.energy/assets/fonts/OFL-Inter.txt).

## WindNext brand

The WindNext name and logo are trademarks of WindNext, vetrna energija, d.o.o. and are not covered by any of the licences above. See [Terms of use](https://windnext.energy/terms.html).

Questions about this page? Write to us.

[info@windnext.energy](mailto:info@windnext.energy)

---

The first wind turbine designed for hills.

WindNext, vetrna energija, d.o.o., Nova Gorica, Slovenia

[Legal notice](https://windnext.energy/legal-notice.html) · [Privacy policy](https://windnext.energy/privacy.html) · [Cookies](https://windnext.energy/cookies.html) · [Terms of use](https://windnext.energy/terms.html) · [Licences and credits](https://windnext.energy/licenses.html) · [Accessibility](https://windnext.energy/accessibility.html) · [AI access](https://windnext.energy/ai.html)

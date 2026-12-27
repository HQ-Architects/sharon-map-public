# אטלס דרום השרון · Southern Sharon Atlas

[Open the public map](https://hq-architects.github.io/sharon-map-public/)

This repository contains the published version of the Southern Sharon map. It includes the browser application, geographic layers and supporting images. The public site and files in this repository are accessible without signing in.

## Using the map

1. Open the map in a desktop browser. No installation is required.
2. Use **שכבות מידע** to toggle a group or an individual layer. Expand a layer to inspect its legend.
3. Select a city to explore local overlays. Select a feature to read its available attributes.
4. Use the download icon beside a supported layer to save its GeoJSON.

**שימוש במפה** — בחרו שכבות דרך **שכבות מידע**. לחצו על עיר כדי לעבור לתצוגה מפורטת, או על פריט במפה כדי לראות את הנתונים שלו. להורדת שכבה זמינה בפורמט GeoJSON לחצו על סמל ההורדה שלצדה.

In the city density views, numbers indicate totals. Darker shades indicate more residents or workers per square kilometre. Consult each layer’s legend and source notes for its year, units and coverage. Future estimates are projections. Some mapped boundaries are approximate.

## Published files

| Path | Contents |
| --- | --- |
| [index.html](index.html) and [assets/](assets/) | Map page and compiled application files |
| [layers.json](layers.json) and [layers/](layers/) | Regional catalog and geographic files |
| [cities.json](cities.json), [city-layers.json](city-layers.json) and [city-layers/](city-layers/) | City profiles, overlay catalog and local data |
| [atlas.json](atlas.json), [atlas.geojson](atlas.geojson) and [images/](images/) | Map styling, supporting geography and images |

## Previewing a copy

From the repository root, run the following with Python 3 installed.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local map](http://127.0.0.1:8000/) and refresh the browser after changes. Opening `index.html` directly can prevent the browser from loading geographic files. Press Ctrl+C in the terminal to stop the server.

## Maintenance

This is a publication repository. Keep development work in the source project. Only publish reviewed files intended for unrestricted public access. Keep credentials, personal contact lists, restricted GIS files and database exports out of this repository.

Before publishing a replacement, verify the regional map, city overlays, legends and GeoJSON downloads. Preserve file paths used by the catalogs and retain existing source credits. Report corrections with the city, layer name and feature identifier where available. Omit confidential information.

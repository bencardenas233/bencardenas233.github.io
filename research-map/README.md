# Research sites map (Earth + Mars)

Two files run the map:

- `index.html`: the map itself. You shouldn't need to edit it.
- `sites.csv`: the list of sites. Edit this in Excel, Google Sheets, or a text editor.

## Adding or changing a site

Each row in `sites.csv` is one marker. Columns:

| column | what goes in it |
|---|---|
| planet | `earth` or `mars` |
| name | shown in bold in the popup and the side list |
| lat, lon | decimal degrees; negative = S / W |
| region | one line under the name |
| description | a sentence or two |
| image | optional: URL of a photo (e.g. uploaded to the repo as `img/ghost-ranch.jpg`) |
| link | optional: URL of a paper, project page, etc. |
| link_text | optional: link label (defaults to "Read more") |

**Mars coordinates:** planetocentric latitude and east-positive longitude.
Values from 0–360°E are fine; the map converts anything above 180 automatically.

If you edit in Excel, save as **CSV UTF-8**. Text with commas in it is fine (Excel adds the quotes).

## Opening on a particular planet

The map opens on Mars by default. Add `?planet=earth` to the URL to open on Earth, for example
`https://USERNAME.github.io/REPO/?planet=earth`

## Basemaps

- Earth: Esri World Imagery and World Topo (switch with the layer button, top right)
- Mars: NASA Mars Trek tiles: MOLA color shaded relief and the Viking MDIM 2.1 color mosaic

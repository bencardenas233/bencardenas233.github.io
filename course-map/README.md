# Course video sites map (Earth)

- `index.html`: the map. No need to edit it.
- `sites.csv`: the list of places. Edit this in Excel, Google Sheets, or right on GitHub.

Columns: `planet` (earth), `name`, `lat`, `lon` (decimal degrees; negative = S / W), `region`,
`description`, `image` (optional photo URL), `link` (optional, e.g. the video), `link_text` (its label).
Several links: separate them with ` | ` in both `link` and `link_text`.
Text containing a comma needs "double quotes" around it (Excel/Sheets add these automatically).

Find coordinates by opening the map with `?coords` on the end and clicking a spot.
If the list contains only Earth sites, the Earth/Mars tabs are hidden automatically.

# IBM Partner Skills Matrix

An interactive map of the 48 IBM products on the Arrow ECS UKI Synergies Map, showing which Arrow
partners have skills in each one. An IBM seller with an opportunity clicks a product, sees the
partners with a track record in it, and opens a partner's card for a short description and a link to
their website.

Partners are listed alphabetically and unranked, all the same size. The evidence and the ranking behind the list live in the Excel report, not here.

## Repo contents

| Path | Purpose |
| --- | --- |
| `index.html` | The whole page: HTML, CSS, JS, the product groups, lanes and products (same layout as the Synergies Map). |
| `data/partners.js` | Generated. Partner names, descriptions, websites, and which products each partner appears on. |
| `fonts/` | Self-hosted IBM Plex Sans and Mono (OFL): latin, plus latin-ext, which loads only for accented characters. No external requests. |

No build step for the page: open `index.html` in a browser (works from `file://` too) or serve the
folder as static files.

## Updating the partners

`data/partners.js` is produced by the build that reads Arrow UK sales-out data, which lives outside
this repo. Do not edit it by hand: change the overrides in the build folder and rebuild. Never commit
sales data, revenue figures, scores or the evidence report to this repo; `partners.js` holds only
names, descriptions, websites and product ids.

## License

IBM product names and trademarks are the property of IBM Corporation. Partner names and trademarks
belong to their owners. IBM Plex is licensed under the SIL Open Font License.

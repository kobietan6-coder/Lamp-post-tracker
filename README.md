# Singapore Lamp Post Incident Locator

A browser-based map for locating Singapore lamp posts, capturing coordinates and recording incident notes.

## Run
Open `index.html` in a modern browser, or publish with GitHub Pages.

## Data
- SLA: `d_1ad7921e25264140dc361e193c095c52`
- LTA: `d_ca109de3e83efdd9a10bc5f3dda70a98`

SLA data is requested on startup. The larger LTA dataset is requested when the map zoom reaches level 14. Downloaded datasets are cached in browser local storage when space permits.

## Publish
In GitHub, open **Settings → Pages** and choose **Deploy from a branch**, select **main** and **/(root)**, then Save. The site will be available at:
`https://kobietan6-coder.github.io/Lamp-post-tracker/`

## Notes
Incident records stay in local browser storage on the device; they are not synced to a server. Coordinates and public datasets should be independently verified before official reporting. This is an independent community tool, not an official government service.

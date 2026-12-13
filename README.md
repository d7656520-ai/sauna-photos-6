# sauna-photos-6

Copies of the photos shown on https://d7656520-ai.github.io/sauna/ (a map of saunas and spas in Portugal), served by GitHub Pages
at https://d7656520-ai.github.io/sauna-photos-6/ so that the site does not lose pictures when the original links (Google, Booking, venue sites)
expire. Not a website: `index.html` carries `noindex`.

Layout: `p/<place-id>/<id>.webp` = viewer size (fits 1024x768), `<id>-m.webp` = 720x540, `<id>-s.webp` = 360x270.
`<id>` is derived from the original photo address, so files are never renamed or replaced in place.
The site holds, for every photo, its original address and source page (the "photo source" link in the viewer).

Photos belong to their authors. Rights holders: to have a photo removed, open an issue in this repository.

Maintained by the site's build tools (`research/saunas/photo_archive/tools/photo_sync.py`); do not edit by hand.

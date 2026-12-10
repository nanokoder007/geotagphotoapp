# GeoTag Godown Photos

A static browser-based photo geotagging tool. It runs in the browser; images are not uploaded to an application server.

## Features

- Add multiple JPEG photos and set an individual capture date/time for each one.
- Select or maintain saved location presets.
- Render a dark phone-style location panel with heading, address, coordinates, timestamp and a coordinate-centered mini-map on the right.
- Correctly orient portrait and landscape images using the embedded image orientation.
- Write GPS and capture-time EXIF metadata into newly generated JPEG files.
- Optionally create distinct adjusted coordinate points within 10 metres of the selected preset. Adjusted coordinates are labelled in the overlay and metadata.
- Download the completed batch as a ZIP. Original photos remain unchanged.

## Run locally

Open `index.html` in a modern browser, or serve this folder using a local static web server.

The app loads PiexifJS and JSZip from jsDelivr and map tiles from OpenStreetMap, so those features require an internet connection.

## Deploy with GitHub Pages

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Push to the `main` branch (or run the workflow manually from **Actions → Deploy to GitHub Pages**).
4. After the workflow succeeds, the app is published at:

   https://nanokoder007.github.io/geotagphotoapp/

## Privacy and map attribution

Photo editing and EXIF processing are performed locally in the browser. Images are not sent to a backend service. Map tiles are requested from OpenStreetMap tile servers; the map is attributed in the rendered overlay.

**Important:** An adjusted GPS point is a simulated offset, not a newly measured camera location. The app visibly identifies adjusted coordinates.

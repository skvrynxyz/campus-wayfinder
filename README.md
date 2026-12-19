# Campus Wayfinder

A responsive campus navigation page for Butwal Multiple Campus, available in English and Nepali.

## Features

- 2D campus map and an optional interactive 3D view
- Selectable starting points and destinations
- Turn-by-turn walking directions
- Floor selection and route summaries
- English/Nepali interface
- Printable QR codes for campus locations
- URL-based starting and destination locations

## Run locally

Open `index.html.html` directly in a modern browser, or serve the project directory with a local static server:

```powershell
cd C:\Users\NIC\Downloads\campus-wayfinder
py -m http.server 8000
```

Then visit `http://localhost:8000/index.html.html`.

## External resources

The 3D view and QR-code generation use CDN-hosted libraries:

- Three.js
- Three.js OrbitControls
- QRCode.js

An internet connection is required for those features. If a library cannot load, the page can fall back to the 2D map or provide QR links where available.

## Customize campus data

Campus locations and routes are defined near the top of `index.html.html`, in the **CAMPUS DATA** section and the `LINKS` data. Update the location names, floor coordinates, and route links to match the real campus.

Location names include English and Nepali labels. The interface stores the selected language in browser local storage.

## QR and direct links

The wayfinder reads `from` and `to` query parameters, for example:

```text
index.html.html?from=entrance&to=library
```

Use the page's admin/QR view to generate printable codes after configuring the available campus locations.

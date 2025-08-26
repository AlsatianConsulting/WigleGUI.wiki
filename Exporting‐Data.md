# Exporting Data

## Basic Tabs
- **Full CSV** and **KML** read directly from the saved JSON pages (not the on-screen table).
- If **Export JSON** is OFF, temporary page JSONs are removed after CSV/KML creation.
- If **Export JSON** is ON, pages are kept (or merged, depending on tab).

## Detail Tabs
- **Full CSV** flattens entry + each point in `locationData/locations`, adding lat/lon/time.
- **KML** writes a Placemark per point.

## File Names
- Basic: `wifi-basic-<runTag>.csv/.kml`, etc.
- Detail: `<basename>.csv/.kml`, plus optional `<basename>.json`.

The Status panel shows where files were written.

# Troubleshooting

- **Missing map**: Install `tkintermapview`. App remains fully usable without it.
- **Auth/401**: Set credentials under **Settings → WiGLE Credentials…**.
- **Empty exports**: Ensure a search ran and that results include coordinates.
- **Where are my JSON pages?** If **Export JSON** is off, the app cleans temporary page files after producing CSV/KML.
- **No results despite expected data**: Check your `country` (blank by default), BBox, date ranges, and pagination (`resultsPerPage` / `searchAfter`).

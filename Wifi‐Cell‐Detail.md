# WiFi/Cell Detail

**Endpoints:** `network/detail` (Wi-Fi), plus cell detail via `operator/lac/cid` fields

## Use Cases
- Wi-Fi: supply `netid` (BSSID).
- Cellular: supply any of `operator`, `lac`, `cid`, `system`, `network`, `basestation`.

## Batch Mode
Provide a text file with one ID per line; each will run as a separate detail request. A summary dialog shows how many CSVs/KMLs were produced.

## Exports
- **Full CSV** and **KML** are generated from the merged/raw JSON.
- If **Export JSON** is ON, page JSONs are merged to a single `.json`. If OFF, they’re removed after export.

The table includes one row per (device × location) with lat/lon and timestamps when available.

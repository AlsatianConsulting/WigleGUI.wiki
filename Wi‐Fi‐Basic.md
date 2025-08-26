# Wi-Fi Basic

**Endpoint:** `network/search`

## Parameters
Common WiGLE fields include:
- Ownership: `onlymine`, `notmine`
- Location: `latrange1/2`, `longrange1/2`, or `closestLat/closestLong`
- Dates: `lastupdt`, `firsttime`, `lasttime` (with **Pick** helpers)
- Network: `netid` (BSSID), `ssid`, `ssidlike`
- Other: `encryption`, `freenet`, `paynet`, `minQoS`, `variance`, `channel`, `frequency`
- Address: `houseNumber`, `road`, `city`, `region`, `postalCode`, `country`
- Pagination: `resultsPerPage`, `searchAfter`

**Country** is a combobox that starts blank; **Clear Params/All** resets it to blank.

## Results Table
Columns: **BSSID**, **SSID**, **Last Updated**, **Lat**, **Lon**

## Workflow
1. Optionally draw a **BBox** on the map or **Use View as BBox**.
2. Toggle **Export Full CSV**, **Export KML**, **Export JSON** as needed.
3. Click **Search**.
4. Status shows **Submitted** URL, **Total in DB**, per-page saves, and **Search complete**.
5. Right-click a row to copy data or choose **Detailed Query** (sends BSSID → WiFi/Cell Detail).

**Exports** are built from the raw JSON pages. If JSON export is OFF, pages are cleaned after export.

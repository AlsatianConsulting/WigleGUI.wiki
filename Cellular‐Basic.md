# Cellular Basic

**Endpoint:** `cell/search`

## Parameters
In addition to generic fields, you get:
- `cell_op`, `cell_net`, `cell_id`
- Generation flags: `showGsm`, `showCdma`, `showLte`, `showWcdma`, `showNr`

## Results Table
Columns: **ID** (`OP_LAC_CID`), **Name**, **GenType**, **Lat**, **Lon**

## Tips
- Right-click **Detailed Query** → **WiFi/Cell Detail**. The app parses the `ID` and auto-fills `operator`, `lac`, `cid`.
- Export/cleanup behavior matches the other basics.

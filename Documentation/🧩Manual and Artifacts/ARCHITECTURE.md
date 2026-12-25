# Architecture of EDITORS.BOM

Plain ES modules and one HTML page. No build step. No server of its own.

## Flow

```text
index.html
  vendor scripts: APKContracts, APKBus (from the portal), APKSoftapp, APKTable
  js/bomApp.js  (the page)
    -> js/bomModel.js  (model)
    -> js/bomIfc.js  (IFC twin)
  parent window (CAD)  <-- cad.like.audio/host@1: bill_of_materials -->  this page
```

## Modules

| File | Lines | First line of its own description |
|---|---:|---|
| `js/bimLibrary.js` | 138 | 📚 THE BIM LIBRARY, CALLED UP HERE (ROAD-3572). The owner, 2026-11-06: "anytime there |
| `js/bomApp.js` | 229 | bomApp.js — the BOM editor. The block goes in and out over cad.like.audio/host@1 |
| `js/bomIfc.js` | 423 | bomIfc.js — THE BILL OF MATERIALS AS A QUERY OVER AN IFC MODEL, AND ITS COST SCHEDULE (bom-fm-1..3). |
| `js/bomModel.js` | 324 | bomModel.js — THE BOM AS OCCURRENCES GROUPED BY TYPE (bom-fm-1, apk.bom/2). |
| `js/bomRowIfc.js` | 31 | bomRowIfc.js — the BOM table's row→IFC mapping (ROAD-3598: every table offers IFC beside CSV). |
| `js/ifc/apk-ifc.mjs` | 603 | Generated contracts IFC kit |
| `js/ifc/ifcOut.mjs` | 192 | ifcOut.mjs — WRITING AN IFC4X3_ADD2 MODEL ON THE CONTRACTS STEP CODEC (js/ifc/apk-ifc.mjs). |

## State and tests

The page holds the model in memory. It writes nothing to `localStorage`. Tests run under Node with `npm test`; they drive the model, the IFC writer and the host link without a browser.

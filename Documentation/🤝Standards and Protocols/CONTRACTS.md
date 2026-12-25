# Contracts kept by EDITORS.BOM

Line numbers are from the tree at the time of writing.

## The CAD block bridge: `cad.like.audio/host@1`

The schema is in EDITORS.CAD.Like.audio `contract/host@1/`. The client is the vendored `vendor/apk-softapp/apk-softapp.js`. It posts to `location.origin` only, and takes messages from `window.parent` only.

| Item | Value | Kept at |
|---|---|---|
| Block type | `bill_of_materials` | `js/bomModel.js:25` |
| Host link | `connectHost` | `js/bomApp.js:59` |
| Block fields | `type` = `bill_of_materials`, schema `apk.bom/2`, with types, occurrences, prices and procurement, and derived `items` | `js/bomModel.js` |
| Editor sends | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `vendor/apk-softapp/apk-softapp.js:277` |
| Editor receives | `load`, `request` | `vendor/apk-softapp/apk-softapp.js:257` |

## App declaration (`describe`)

Declared with `APKSoftapp.describe()` at `js/bomApp.js:30`. The `?` button (F1) shows these lists in the page.

### Inputs

| Name | From | Line |
|---|---|---|
| BOM block | the CAD (when opened from a drawing), or a .json file via Open | 34 |
| Rig model (.ifc) | Open an .ifc, or Open Bench (GET /api/bim/bom + /api/bim/bom.ifc when the BIM API is up, else /api/bim/bench.ifc): each line is a type, qty = its occurrences | 35 |
| Device library | the BIM library (📚 Library, Ctrl+Shift+L, or a part dragged from it): each line keeps its bimId and bimRef | 36 |
| On the network | the bus: devices discovered by scanners and agents (kinds in config/discovery.json) | 37 |

### Outputs

| Name | To | Line |
|---|---|---|
| BOM block | the CAD on Save & Return and on every edit | 40 |
| bom.json + bom.ifc | standalone Save: the apk.bom/2 block and its IFC4X3 twin (cost schedule, orders, suppliers, makers over the rig) | 41 |
| bom_schedule.csv | a download (Export CSV) | 42 |
| bom_schedule.ifc | a download (Export IFC): the lines shown, each an IfcCostItem with its unit cost, qty and APK_Procurement (bomRowIfc.js) | 43 |

### Controls

| Name | How | Line |
|---|---|---|
| Open / Open Bench / Save & Return / Close | header buttons (Open takes .ifc or .json) | 46 |
| 📚 Library | add one or more parts from the BIM library (Ctrl+Shift+L), or drop a part dragged from it on the table | 47 |
| Table cells | edit description, qty (planned units; placed ones stay), unit cost, procurement status, supplier, PO in place (SKU and maker are the part's); row button deletes the planned units | 48 |
| Filter | type to filter the lines by any column | 49 |
| Discovered | shows what the bus has discovered; Add line puts one in the BOM | 50 |
| Export CSV | download the schedule as CSV | 51 |
| Export IFC | download the schedule as IFC4X3_ADD2 (the table's IFC export) | 52 |

Problem codes from `contracts/problems/problems.json`: `bad_json`, `bad_input`, `file_unreadable`, `not_in_cad`, `bus_missing`.

## Files

- `bom.json`: the `apk.bom/2` block.
- `bom.ifc`: IFC4X3_ADD2 twin with `IfcCostSchedule`, `IfcCostItem`, `IfcProjectOrder` and supplier and maker `IfcActor`.
- `bom_schedule.csv` and `bom_schedule.ifc`: exports.

The IFC code is `js/bomIfc.js`. It follows ISO 16739-1:2024 (IFC4X3_ADD2) as ISO 10303-21 text.

## HTTP routes used (BIM server)

| Route | Kept at |
|---|---|
| `GET /api/bim/bom?rig=bench` | `js/bomApp.js:18` |
| `GET /api/bim/bom.ifc?rig=bench` | `js/bomApp.js:19` |
| `GET /api/bim/bench.ifc` | `js/bomApp.js:16` |

## BIM library picker: `apk.bim.library@1`

`window.APKLibrary.pick({filter, multiple})` returns `[{bim, ref}]`. A cancel rejects with `AbortError`. A placed element keeps `bimId` and `bimRef` `{part, url, rev}`. Kept at `js/bimLibrary.js:21` (script address), `js/bimLibrary.js:26` (drag type `application/x-apk-bim`) and `js/bimLibrary.js:27` (Ctrl+Shift+L).

## Bus

`APKSoftapp.discoveredPanel` with the kinds in `config/discovery.json`.

## Configuration files

| File | Keys |
|---|---|
| `config/discovery.json` | `kinds` |

## Shared web files (vendored)

| File | What it gives |
|---|---|
| `vendor/apk-contracts/` | `window.APKContracts`: topic builders, presence rule, problem catalogue, design tokens |
| `vendor/apk-softapp/apk-softapp.js` | `window.APKSoftapp`: host bridge, `describe`, problem cards, `saveModel`, `openModel`, `discovered` |
| `vendor/apk-table/` | `window.APKTable`: every table on the page |
| `/FrontEnd/shared/apk-bus.js` | `window.APKBus`, from the portal, not vendored |

The copies are generated. Do not edit them here. The source is `shared/` in the APK.audio monorepo.

## Exported functions and classes

| Name | Kind | Kept at | What the source says |
|---|---|---|---|
| `PICKER_URLS` | const | `js/bimLibrary.js:21` |  |
| `setPickerUrls(urls)` | function | `js/bimLibrary.js:25` | Where this page loads the picker from, in order (a host's config point). |
| `BIM_MIME` | const | `js/bimLibrary.js:26` |  |
| `SHORTCUT` | const | `js/bimLibrary.js:27` |  |
| `loadLibrary({ doc = globalThis.document, urls = pickerUrls } = {})` | function | `js/bimLibrary.js:44` | window.APKLibrary, loading the picker the first time. |
| `bimRefOf(item)` | function | `js/bimLibrary.js:54` | The BIM reference as an element keeps it: {part, url, rev}, plus globalId once ROAD-3579 fills it. |
| `bimFields(item)` | function | `js/bimLibrary.js:63` | {bimId, bimRef} for an element made from a pick or a drop. |
| `pickFromLibrary(opts = {})` | function | `js/bimLibrary.js:69` | Open the library; |
| `isLibraryShortcut(e)` | function | `js/bimLibrary.js:80` | Is this the library shortcut (Ctrl/⌘+Shift+L)? |
| `libraryButton` | function | `js/bimLibrary.js:88` | The 📚 Library button: a click — or Ctrl/⌘+Shift+L anywhere on the page — opens the library and hands each picked {bim, ref} to onItems(items). |
| `readLibraryDrop(e)` | function | `js/bimLibrary.js:121` | {bim, ref} carried by a drop of the picker's drag source, or null. |
| `acceptLibraryDrops(el, onItem)` | function | `js/bimLibrary.js:131` | Let `el` take parts dragged from the library: onItem({bim, ref}, event). |
| `BomApp` | class | `js/bomApp.js:24` |  |
| `BOM_PROJECTION` | const | `js/bomIfc.js:39` |  |
| `PROCUREMENT` | const | `js/bomIfc.js:40` |  |
| `FASTENER_PREDEFINED` | const | `js/bomIfc.js:62` |  |
| `ACCESSORY_PREDEFINED` | const | `js/bomIfc.js:64` |  |
| `slug` | const | `js/bomIfc.js:67` |  |
| `kitClass(entry = {})` | function | `js/bomIfc.js:71` | The IFC class a kit entry is: its role's, with the entry's own PredefinedType when IFC has the word. |
| `bomQuery(input)` | function | `js/bomIfc.js:82` | Read an IFC text (or a parsed StepFile) into the BOM's types, occurrences and cost data. |
| `bomToIfc(model)` | function | `js/bomIfc.js:236` | The BOM model (bomModel.js BomModel) as IFC4X3_ADD2 STEP text: over its rig when it has one. |
| `BOM_BLOCK_TYPE` | const | `js/bomModel.js:25` |  |
| `BOM_SCHEMA` | const | `js/bomModel.js:26` |  |
| `BOM_STATUSES` | const | `js/bomModel.js:27` |  |
| `BomModel` | class | `js/bomModel.js:34` |  |
| `bomRowIfc(model)` | function | `js/bomRowIfc.js:10` | bomRowIfc.js — the BOM table's row→IFC mapping (ROAD-3598: every table offers IFC beside CSV). |
| `label` | const | `js/ifc/ifcOut.mjs:18` |  |
| `ident` | const | `js/ifc/ifcOut.mjs:19` |  |
| `textv` | const | `js/ifc/ifcOut.mjs:20` |  |
| `str` | const | `js/ifc/ifcOut.mjs:21` |  |
| `isRef` | const | `js/ifc/ifcOut.mjs:22` |  |
| `refs` | const | `js/ifc/ifcOut.mjs:23` |  |
| `enumOf` | const | `js/ifc/ifcOut.mjs:24` |  |
| `textOf` | const | `js/ifc/ifcOut.mjs:25` |  |
| `isMarker` | const | `js/ifc/ifcOut.mjs:30` | The first entity of an APK projection: IfcCostSchedule / IfcWorkSchedule / IfcWorkPlan, Identification apk.<x>/<n>. |
| `IfcOut` | class | `js/ifc/ifcOut.mjs:32` |  |
| `referrers(file, type, at)` | function | `js/ifc/ifcOut.mjs:165` | id -> [entities that reference it at argument `at`] for one relationship type. |
| `containers(file)` | function | `js/ifc/ifcOut.mjs:178` | element id -> the IfcSpace / IfcBuildingStorey / … it is contained in (IfcRelContainedInSpatialStructure). |
| `dateTime(d)` | function | `js/ifc/ifcOut.mjs:188` | An ISO 8601 date (YYYY-MM-DD) as an IfcDateTime at 00:00, or null. |

## Launcher entry and tests

`display.json` names the launcher entry. `npm test` runs `node --test` (`package.json`).

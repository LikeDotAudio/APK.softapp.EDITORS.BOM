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

## Audit additions

### Block `apk.bom/2`

| Field | Content | Kept at |
|---|---|---|
| `type`, `schema`, `id`, `title`, `currency`, `source` | `id` is `bom_` + base-36 time; `currency` defaults to `USD`; `source` is `{name, project, schema, bom?, rig?}` | `js/bomModel.js:283` |
| `types{key}` | `key, part, name, desc, mfr, model, sku, entity, predefined, elementType, bimRef?, kit?, drive?, serverQty?, diameterMm?, lengthMm?` | `js/bomModel.js:99` |
| `occurrences[]` | `gid, type, tag, name, from` (`rig`, `pick`, `thing`, `kit`, `line`), `serial?, mac?, kitOf?, place?` (`SITE`/`FACTORY`), `location?` | `js/bomModel.js:8` |
| `prices{key}`, `procurement{key}` | unit price; `{status, supplier?, po?, leadTime?, quote?, site?}` | `js/bomModel.js:11` |
| Derived `items`, `totalCost`, `itemCount` | each item: `id, key, sku, mfr, desc, qty, unitCost, status, supplier, po, placed, kit, bimId?, bimRef?, drive?, mac?, serial?` | `js/bomModel.js:62` |
| Procurement status | `Specified`, `Quoted`, `Ordered`; a v1 `Received`/`Staged`/`Installed` becomes `Ordered` with `site` | `js/bomModel.js:182` |
| v1 input | an array, or `{items[]}` with `bimId, id, desc, sku, mfr, qty, unitCost, status, mac, serial, bimRef` | `js/bomModel.js:317` |
| Part assembly (kit) | `assembly[{part, qty, role, place, name?, manufacturer?, model?, part_number?, predefined?, diameter_mm?, length_mm?}]`; role `fastener`, `mount`, `accessory`, `supply` | `js/bomModel.js:128`, `js/bomIfc.js:56` |
| Identity | MAC (`aa:bb:cc:dd:ee:ff`, 6 to 8 octets) or serial; a discovered thing without one is refused | `js/bomModel.js:152` |

Server body `apk.bim.bom/1`: `{schema, rig, lines[{type, qty, ref?, drive?, manufacturer?, part_number?, model?}], totals.occurrences, warnings[]}` (`js/bomModel.js:261`, `js/bomApp.js:196`).

### IFC written and read

| Item | Content | Kept at |
|---|---|---|
| Projection marker | `IfcCostSchedule` Identification `apk.bom/2`; a new save removes the earlier run of it first | `js/bomIfc.js:39`, `js/ifc/ifcOut.mjs:57` |
| Sets | `Pset_ManufacturerTypeInformation`, `Pset_ManufacturerOccurrence.SerialNumber`, `APK_Identity` (`IdentityKey`, `MacAddress`), `APK_Procurement` (`Status`, `LeadTime`, `QuoteReference`) | `js/bomIfc.js:262` |
| Cost and order entities | `IfcCostSchedule`, `IfcCostItem`, `IfcCostValue`, `IfcQuantityCount`, `IfcProjectOrder`, `IfcActor` (SUPPLIER, MANUFACTURER), `IfcMonetaryUnit` | `js/bomIfc.js:322` |
| Own-model units | millimetre, kilogram, watt; header time `1970-01-01T00:00:00` | `js/ifc/ifcOut.mjs:90` |
| Table export row | `IfcCostItem` with `cost {unit, quantity, currency: 'USD'}` and `APK_Procurement`; the file name is `bom_schedule`. The currency is fixed to USD here | `js/bomRowIfc.js:10` |

### Page, keys and command line

| Item | Value | Kept at |
|---|---|---|
| Library button script | tries `/APK%3AOS/system/bim/library/picker.js`, then the same path on `https://apk.audio` | `js/bimLibrary.js:21` |
| Table id | `bom-items`; discovered table `bom-discovered` | `js/bomApp.js:96`, `js/bomApp.js:68` |
| Global | `window.bomApp` | `js/bomApp.js:227` |
| `config/discovery.json` | `kinds`: case-insensitive parts of a protocol name, scanner kind or `device_class`; empty shows all; `_about` is a comment | `config/discovery.json:3` |
| `node tests/fixtures/make_ifc_codec.mjs [--check]` | builds `js/ifc/apk-ifc.mjs`; exit 1 stale, 2 no contracts | `tests/fixtures/make_ifc_codec.mjs:68` |
| `python3 -I tests/fixtures/ifc_oracle.py <file.ifc> <expect.json>` | one JSON line; exit 3 without IfcOpenShell | `tests/fixtures/ifc_oracle.py:6` |
| `APK_IFC_PYTHON` | enables the oracle test | `README.md:29` |

`js/ifc/apk-ifc.mjs` is a generated copy of `contracts/src/ifc`. `js/ifc/ifcOut.mjs` states that EDITORS.Readiness and EDITORS.RACI keep the same file.

## Audit coverage

Read in full: `js/bomModel.js`, `js/bomApp.js`, `js/bomIfc.js`, `js/bomRowIfc.js`, `js/bimLibrary.js`, `js/ifc/ifcOut.mjs`, `config/discovery.json`, `display.json`, `package.json`, `README.md`, the body of `index.html`, `tests/serverBom.test.mjs`, `tests/fixtures/make_ifc_codec.mjs`.
Read in part: `js/ifc/apk-ifc.mjs` (header; generated), `tests/discovered.test.mjs`, `tests/fixtures/ifc_oracle.py`, the `<head>` of `index.html` (not read).
Not read: `css/theme.css`, `tests/bimLibrary.test.mjs`, `tests/bom.test.mjs`, `tests/bomBlock.test.mjs`, `tests/bomIfc.test.mjs`, `tests/rowIfc.test.mjs`, `tests/softapp-harness.mjs` (same bytes as `hostWorld.mjs`, read in EDITORS.AdapterBuddy), `tests/fixtures/` data, `vendor/`.

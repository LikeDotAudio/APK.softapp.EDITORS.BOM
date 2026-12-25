# Bill of Materials Editor: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This editor is the bill of materials for one drawing or one rig. A line is a part type. The quantity is the number of placed occurrences of that type. Prices and purchase data are project data that this editor adds.

## Before you start

- A web browser.
- The repository served over HTTP. The page uses ES modules, so a `file://` address does not work.

## Start the editor

1. In the APK.audio OS, open **Purchasing → Materials & Costing → BOM Bill of Materials Editor**.
2. On the portal, open `http://<host>:8080/Softapps/EDITORS/EDITORS.BOM/`.
3. Alone, serve this folder over HTTP and open `index.html`.

The portal serves the copy that is in its image. Rebuild `WEB.Frontend-Assets` after you change this repository.

Without the portal, the page has no bus. File functions still work.

## Screen

![Bill of Materials Editor](../%F0%9F%93%B8Shots/bom.png)

*Standalone page with the repository test fixture `tests/fixtures/bom-kit.ifc.gz` loaded.*

- The top bar shows the filter, the total extended cost and the number of lines.
- **Qty** is the number of occurrences. **Placed** is the number that the rig already holds.
- The row button deletes only the planned units.
- The **?** button at the bottom left (or F1) lists inputs, outputs and controls.

## Operate

### Fill the bill

1. Press **📚 Library** (or Ctrl+Shift+L) and pick parts from the BIM library.
2. Press **Open Bench** to load the parts of the bench rig.
3. Press **Open** to load an `.ifc` file or a BOM `.json` file.
4. Press **Discovered** to add a device that the bus found.

### Price the bill

1. Type the unit cost in the table.
2. Select the procurement status: Specified, Quoted or Ordered.
3. Type the supplier and the purchase order number.

### Save and export

1. Press **Save & Return** to save.
2. Press **Export CSV** to download the schedule as CSV.
3. Press **Export IFC** to download the lines shown as IFC cost items.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The bill is empty | No part is picked and no file is open | Use **📚 Library**, **Open** or **Open Bench** |
| A line shows cost 0 | The BIM library keeps no prices | Type the quoted unit cost |
| **Open Bench** fails | The BIM server does not answer | Start DATABASE.server.BIM, then retry |
| Open shows "no items list" | The `.json` file is not a BOM block | Open a BOM block or an `.ifc` file |
| A quantity does not go down | The rig holds those units | Remove them in the rig, not in the bill |

## Limits

- No blank typed lines. Each line is a part with a BIM reference.
- Received, Staged and Installed are not procurement states. They belong to EDITORS.Readiness.
- The library keeps no price. The editor never invents one.

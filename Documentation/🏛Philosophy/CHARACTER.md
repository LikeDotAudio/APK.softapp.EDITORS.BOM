# Character of EDITORS.BOM

The quotes are lines from this repository.

## Voice

### The bill is a question, not a list

> bomModel.js — THE BOM AS OCCURRENCES GROUPED BY TYPE (bom-fm-1, apk.bom/2).
>
> `js/bomModel.js:3`

### Screws are things

> away planned ('pick') occurrences, never one the rig carries. Kits are expanded per occurrence, so two
>
> `js/bomModel.js:15`

### Its error for a moved file

> if (isRef(v) && dead.has(v.id)) throw new Error(`#${who.id}=${who.type} points into the ${projection} projection: the file was rewritten after it was saved`);
>
> `js/ifc/ifcOut.mjs:66`

### Two reads can disagree, and it says so

> (the two were read at different times), never overwritten. Returns {lines, differ, warnings}.
>
> `js/bomModel.js:260`

## Odd choices and why

- A kit is expanded for each device. Two amplifiers with four screws each give eight screw occurrences.
- The server count and the file count can differ. The editor names the line. It does not overwrite either number.

## Scars shared with the family

- The editor uses the one softapp client. It replaced a private block bridge in each editor (see the header of `vendor/apk-softapp/apk-softapp.js`).
- The client shows a problem as a card with a code, a cause, steps and Retry (`showProblem`).

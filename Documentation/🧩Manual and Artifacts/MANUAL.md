# DATA.KICAD — manual

← [Wiki home](../README.md)

## Purpose

This repository holds two things. `SRC/Reference/KLC/` is a copy of the KiCad Library Conventions (KLC), with a script that indexes it. `SRC/Research/` is a frozen experiment that models a routing matrix as a SPICE circuit.

No container runs from this repository.

## Before you start

- You need Python 3 to run the index script.
- You need `jq` to read the index as shown.

## Find a KiCad rule

1. Open `SRC/Reference/KLC/klc-rules.json`.
2. Find the rule identifier, for example `S4.2`.
3. Open the file that the entry names.

The picture shows the number of rules in each section and the pin rules.

![105 rules by section and the titles of the S4 pin rules](../📸Shots/klc-rules.png)

## Refresh the rule index

1. Copy the new KLC text into `SRC/Reference/KLC/`.
2. Run the script from the repository folder:

```bash
python3 -I SRC/Reference/KLC/build_index.py
```

3. To write the JavaScript module also, add `--js` and the path of `klcRules.js`.

The script prints the number of rules and reference designators.

## The research pages

CAUTION: The research code is frozen. Do not run `server.ts` on a node. It uses port 8080, which the Storage-Portal uses.

`index.htm` shows an 8 by 8 crosspoint grid and a chart. It sends the routes to `server.ts`. The picture shows the page with no server.

![Video Routing Matrix page with an 8 by 8 grid and an empty chart](../📸Shots/matrix-controller.png)

`Spice to dxf3.htm` shows a netlist in a text box and a drawing of its stages.

![SPICE matrix visualizer with the sample netlist and two stages drawn as unused](../📸Shots/spice-to-dxf.png)

The maintained tool for this work is `EDITOR.simulator.SPICE` in `POD.THIN/Softapps/EDITORS/`.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| Each stage shows `UNUSED` | The page reads a control source only from lines with 6 words or more. The sample lines have 5 | Use `EDITOR.simulator.SPICE` |
| `Download DXF` gives no file | The button writes only a message | Use `EDITOR.simulator.SPICE` |
| `Cannot send: Not connected to the SPICE backend.` | `server.ts` does not run | This is correct. Do not start it on a node |
| The index script reads no rules | The `content/` folder is absent | Restore the copy of the KLC text |

## Limits

- The KLC text is a copy from 2026-11-07. It does not update itself.
- The KLC text has its own licences: GPL-3 and CC-BY 3.0.
- The repository name says KiCad. The GitHub remote is `APK.plugin.vendors.SPICE`.

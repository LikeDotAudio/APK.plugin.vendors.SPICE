# Contracts — DATA.KICAD

← [Wiki home](../README.md)

## `SRC/Reference/KLC/build_index.py`

| Item | Meaning |
|---|---|
| Arguments | `--js <path>`: also write the data as an ES module |
| Reads | `content/{general,symbol,footprint,model}/**/*.adoc` (the `title` line), `refdes.html` |
| Writes | `klc-rules.json`, `refdes.json`, and the `--js` file |
| Output | `<n> rules, <n> reference designators` |

`klc-rules.json`: `{ "<id>": {"title", "section", "file"} }`. The id matches `[GSFM]<number>[.<number>]`. `section` is `General`, `Symbol`, `Footprint` or `3D model`. Keys are sorted by letter, then by number.

`refdes.json`: `[{"refdes", "type"}]`, from the KLC S6.1 table.

Generated ES module exports: `KLC_RULES` (id to title), `KLC_REFDES` (designator to type), `klcUrl(id)` (the page on klc.kicad.org).

Consumers: `POD.THIN/Softapps/DATATYPE/DATATYPE.KiCad/js/klcRules.js` (and `EDITORS` KiCad, as the script's docstring says). Code cites a rule as `KLC S4.2`.

## The frozen research sketch

`server.ts` (never run on a node):

| Item | Value |
|---|---|
| Port | WebSocket `8080` |
| Receives | `{"action": "update_routes", "routes": [<node name>, ...]}` |
| Writes | `Dynamic_Matrix.cir` in the working folder, then `ngspice -b` |
| Sends | `{"action": "chart_data", "data": [{"<column>": number}]}` |

`index.htm` route names are `v1_ctrl_<input>_<output>`; it plots `v(vid_in_1)` and `v(vid_final_2)`. It loads Chart.js 4.4.1 from jsDelivr.

`generate_matrix.js` writes `full_matrix_sim.cir` in the working folder: `.model MatrixSW SW(Ron=0.1 Roff=1Gig Vt=2.5 Vh=0.5)`, `.SUBCKT CROSSPOINT in out ctrl`, `VID_MATRIX_30x30`, `AUD_MATRIX_100x100`, `.tran 10n 1m`.

## Standards

KiCad Library Conventions (klc.kicad.org), dual GPL-3 / CC-BY 3.0 (`LICENSE*` beside the copy). SPICE netlist syntax as ngspice reads it.

## More contracts of the research sketch

| Item | Value | Kept at |
|---|---|---|
| `server.ts` output parsing | ngspice `-b` standard output: a header line that starts `Index` and contains `time`, then a `---` line, then rows until a blank line | `server.ts:63-89` |
| `index.htm` grid | 8 x 8 crosspoints (`inputs`, `outputs`); chart series keys `time`, `v(vid_in_1)`, `v(vid_final_2)` | `index.htm:83-84`, `:177-179` |
| `Spice to dxf3.htm` input | A netlist text area. It reads `V_...` lines with 6 or more fields (node, voltage) and `X_...` lines; a control above 2.5 V means active. "Download DXF" writes only a log line and a status text; it makes no file. | `Spice to dxf3.htm:268-299`, `:371-373` |

## Audit coverage

Read for this audit (comment-only and blank lines skipped): `README.md`, `SRC/Reference/KLC/{README.adoc,build_index.py,refdes.html,LICENSE}`, `SRC/Research/SPICE-routing-research/{generate_matrix.js,server.ts,index.htm,Spice to dxf3.htm,Audio and Video Matrix.cir,Install Spice/first.cir}`, and as samples the start of `klc-rules.json`, `refdes.json` and `full_matrix_sim.cir`.

Not read: the KLC rule text (`SRC/Reference/KLC/content/**/*.adoc`, `data/fpnaming/*.yaml`; copied third-party text), `LICENSE.CCBY`, `LICENSE.GPL3`, the rest of the generated netlist and JSON.

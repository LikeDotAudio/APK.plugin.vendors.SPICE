# Architecture — DATA.KICAD

← [Wiki home](../README.md)

Two parts with no code in common.

## SRC/Reference/KLC (live)

```
content/{general,symbol,footprint,model}/  rules as AsciiDoc
data/fpnaming/                             footprint naming tables
refdes.html                                S6.1 reference designators
build_index.py  ->  klc-rules.json, refdes.json, [--js] klcRules.js
```

The softapp `DATATYPE.KiCad` imports the generated module. Nothing else in the repository runs.

## SRC/Research/SPICE-routing-research (frozen)

| File | Role |
|---|---|
| `generate_matrix.js` | writes a netlist: two 30×30 video stages with patch points and a 100×100 audio stage, crosspoints as `SW` switches |
| `full_matrix_sim.cir`, `Audio and Video Matrix.cir` | netlists of that matrix |
| `server.ts` | WebSocket server: on `update_routes` writes `Dynamic_Matrix.cir`, runs `ngspice -b`, sends the result back |
| `index.htm` | "A/V Matrix Controller", the client of `server.ts` |
| `Spice to dxf3.htm` | the last of four drafts of a netlist previewer |
| `Install Spice/first.cir` | first ngspice test: an RC low-pass with 100 Hz and 10 kHz sources |

Superseded by `EDITOR.simulator.SPICE` (`netlist_to_dxf.py`, `signal_path.py`).

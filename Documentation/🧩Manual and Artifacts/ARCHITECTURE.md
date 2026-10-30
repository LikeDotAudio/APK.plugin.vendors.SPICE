# Architecture — DATA.KICAD

← [Wiki home](../README.md)

Everything is in `SRC/Research/Node rendering - ki cad/`. The experiment: model an A/V routing matrix as a SPICE netlist, simulate it with ngspice, draw it as DXF.

| File | Role |
|---|---|
| `generate_matrix.js` | `node generate_matrix.js` writes a netlist for a 30×30 video matrix with patch points plus an audio matrix; crosspoints are `SW` switches |
| `full_matrix_sim.cir`, `Audio and Video Matrix.cir` | netlists of that matrix |
| `server.ts` | WebSocket server on `ws://localhost:8080`: on `update_routes` it writes `Dynamic_Matrix.cir`, runs `ngspice -b`, streams the result back (needs `ws` and `ngspice`) |
| `index.htm` | "A/V Matrix Controller", the client of `server.ts` |
| `Spice to dxf.htm` … `Spice to dxf3.htm` | four standalone generations of a SPICE → DXF converter/previewer |
| `Install Spice/first.cir` | first ngspice test: an RC low-pass with 100 Hz and 10 kHz sources |

Data flow when run by hand: `index.htm` → `update_routes` → `server.ts` → `Dynamic_Matrix.cir` → `ngspice -b` → result → page.

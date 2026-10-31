# DATA.KICAD

**Wiki:** [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

Research notes on rendering a node's routing as a circuit: an A/V matrix modelled as a SPICE netlist, simulated with ngspice and drawn as DXF. Despite the name, there are no KiCad files here — the work is SPICE and HTML.

**Frozen, superseded by [EDITOR.simulator.SPICE](../../../POD.THIN/Softapps/EDITORS/EDITOR.simulator.SPICE)** (`netlist_to_dxf.py`, `signal_path.py`). Nothing here is maintained or run; it is kept as the record of the experiment. The editor's tests carry their own frozen copy of the 30×30 netlist (`fixtures/full_matrix_sim.cir.gz`) and no longer read this folder; its remaining mentions of this path are provenance comments.

| | |
|---|---|
| **Recipe** | none — data, not a container: other stacks read it or copy it in |
| **Source** | `SRC/` (this repository — https://github.com/LikeDotAudio/APK.plugin.vendors.KICAD.git) — `SRC/Research/Node rendering - ki cad/` — no crate |
| **Used by** | reference data; nothing builds it. `POD.THIN/OS/system/pipeline.json` places it at `PODS/POD.THICK/DATA/DATA.KICAD/SRC/Research/…` |

Was `Vendors/kiCad/` in the retired VENDORS repository.

## What is in the folder

| File | What it is |
|---|---|
| `generate_matrix.js` | Node script that writes a SPICE netlist for a 30×30 video matrix plus patch points and an audio matrix (crosspoints as `SW` switches) |
| `full_matrix_sim.cir`, `Audio and Video Matrix.cir` | Netlists of that matrix (the first is the generator's output) |
| `server.ts` | WebSocket server on `ws://localhost:8080`: on `update_routes` it writes `Dynamic_Matrix.cir`, runs `ngspice -b` and streams the result back. Needs `ws` and `ngspice`; a sketch, never wired into a stack — **do not run it on a node** (8080 is Storage-Portal's; it validates nothing) |
| `index.htm` | "A/V Matrix Controller" — the page that talks to `server.ts` (Chart.js pinned to 4.4.1) |
| `Spice to dxf3.htm` | "SPICE A/V Matrix & Patch Visualizer" — the last of four generations of a SPICE → DXF converter/previewer (the three earlier drafts were pruned 2026-10-30; git history keeps them) |
| `Install Spice/first.cir` | First ngspice test: an RC low-pass with 100 Hz and 10 kHz sources |

## Philosophy

- **Research is kept, not shipped.** The folder is a record of an experiment, versioned so it is not lost, and deliberately not in any image (no `Docker/`, no workspace membership).
- **Routing is a circuit.** The experiment's premise: a crosspoint is a switch with an on-resistance, so a routing table can be simulated and drawn rather than only listed (`generate_matrix.js`, `.model MatrixSW SW(...)`).

Plans for this repo live in the house roadmap, `Documentation/🛣Roadmap/roadmap.htm` in APK.audio.

---

*© 2026 — Written & Maintained by Anthony P. Kuzub. MIT Licence.*

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

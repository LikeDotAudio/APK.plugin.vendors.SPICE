# DATA.KICAD

**Read:** [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

**Wiki:** [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

Two things: **the KiCad reference** we develop against (`SRC/Reference/`, live) and research notes on rendering a node's routing as a circuit (`SRC/Research/`, frozen).

## SRC/Reference/KLC — the KiCad Library Conventions

KiCad is a target: what we write must open in KiCad 10 and could be merged into the stock library
([kicad-symbols](https://gitlab.com/kicad/libraries/kicad-symbols)). The rules are the KiCad Library Conventions
([klc.kicad.org](https://klc.kicad.org)); `SRC/Reference/KLC/` is their source text (`content/`: every G / S / F / M rule as
AsciiDoc; `data/fpnaming/`: the footprint naming tables; `refdes.html`: the S6.1 reference designators), copied from
gitlab.com/kicad/libraries/klc on 2026-11-07, dual GPL-3 / CC-BY 3.0 (`LICENSE*` beside it). Look a rule up there when
developing; cite it in code as `KLC S4.2`.

`python3 -I SRC/Reference/KLC/build_index.py --js <DATATYPE.KiCad>/js/klcRules.js` writes `klc-rules.json` (rule id →
title, section, file), `refdes.json`, and the ES module the KiCad softapps import. Re-run it after refreshing the copy.

Who uses it: **DATATYPE.KiCad** `js/kicadLibrary.js` — reads any KiCad 6–10 `.kicad_sym` (a whole kicad-symbols checkout
parses: 22 916 symbols, 0 failures, every file written back unchanged), makes a KLC symbol from a BIM part or its IFC type,
writes KiCad 10 files with our `APK_*` fields or the bare kicad-symbols layout (`<Library>.kicad_symdir/<Name>.kicad_sym`),
and checks a symbol against KLC rule by rule.

## SRC/Research — frozen

**Frozen, superseded by [EDITOR.simulator.SPICE](../../../POD.THIN/Softapps/EDITORS/EDITOR.simulator.SPICE)** (`netlist_to_dxf.py`, `signal_path.py`). Nothing here is maintained or run; it is kept as the record of the experiment. The editor's tests carry their own frozen copy of the 30×30 netlist (`fixtures/full_matrix_sim.cir.gz`) and no longer read this folder; its remaining mentions of this path are provenance comments.

| | |
|---|---|
| **Recipe** | none — data, not a container: other stacks read it or copy it in |
| **Source** | `SRC/` (this repository — https://github.com/LikeDotAudio/APK.plugin.vendors.SPICE.git) — `SRC/Research/SPICE-routing-research/` — no crate |
| **Used by** | `SRC/Reference/KLC` → DATATYPE.KiCad (`js/klcRules.js`); `SRC/Research` is reference data nothing builds. `POD.THIN/OS/system/pipeline.json` places it at `PODS/POD.THICK/DATA/DATA.KICAD/SRC/Research/…` |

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
**Smoke test** — ✅ PASS 1/1 since 2026-11-12 00:15 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

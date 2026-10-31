# 🔍 Architecture audit — DATA.KICAD (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
Research record: an A/V routing matrix modelled as a SPICE netlist, simulated with ngspice and drawn as DXF. Not shipped — no `Docker/`, no build. Contents (`SRC/Research/Node rendering - ki cad/`): a Node netlist generator, a TypeScript WebSocket sketch, five standalone HTML pages and three `.cir` netlists (~12.8k lines, 10.9k of them the generated `full_matrix_sim.cir`). Sampled: every source file; grepped the monorepo for inbound references.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| EDITOR.simulator.SPICE (`PODS/POD.THIN/Softapps/EDITORS/…`) | `test_io_roundtrip.py:41-43` builds a `../../../../POD.THICK/DATA/DATA.KICAD/SRC/Research/…` path and reads these netlists; `examples/av_matrix.py`, `signal_path.py`, `netlist_to_dxf.py` cite them | Supplier (consumer reads raw files across repos) — that editor is the successor of this research |
| `POD.THIN/OS/system/pipeline.json:272` | places this folder by path | Conformist |
| ngspice, `ws` npm package | `server.ts` spawns `ngspice -b`, opens `WebSocketServer({port: 8080})` | direct vendor use (prototype) |
| Chart.js CDN | `index.htm:8` `https://cdn.jsdelivr.net/npm/chart.js` (unversioned) | direct vendor use |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 2 | Nothing reaches in or out any more (the SPICE editor has its own fixture); the repo remote and folder name still do not describe the content. |
| Boundary Integrity | 2 | Prototype code still calls `ws`/`child_process` directly — acceptable as a frozen sketch, now marked never-run; CDN pinned. |
| Duplication Control | 3 | One generation of the SPICE→DXF page kept; the maintained one is EDITOR.simulator.SPICE. |
| Testing & Contracts | 2 | No tests here, by design (frozen research); nobody depends on its files. |
| Change management | 2 | Frozen/superseded stated; rename pending (needs owner). |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good — honest about what it is.** [README.md](../../README.md) says there are no KiCad files here, that nothing builds it, and that it is frozen and superseded by EDITOR.simulator.SPICE.
2. **Needs owner: rename.** The remote `APK.plugin.vendors.KICAD` and the folder `Node rendering - ki cad` (spaces, misleading) do not describe SPICE research. A rename touches GitHub (owner) and the root `POD.THIN/OS/system/pipeline.json:272`.

# Delivery — DATA.KICAD

← [Wiki home](../README.md)

Not built, not tested, not baked into any image, not served. It is delivered only as a git repository. To try it: open `Spice to dxf3.htm` in a browser, or run `server.ts` with `ws` and a local `ngspice` and open `index.htm`. Smoke: `python3 .apk.scripts/smoke.py PODS/POD.THICK/DATA/DATA.KICAD` (root; repo pushed) — [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).

**Not automated:** everything. No live URL.

## Delivered from the 2026-10-30 audit
- **Renamed to match content** — remote `APK.plugin.vendors.KICAD` → `APK.plugin.vendors.SPICE` (redirect kept) and the research folder `Node rendering - ki cad` → `SPICE-routing-research`, 2026-10-31 with the owner's go-ahead. Root `pipeline.json` and `.gitmodules` updates handed to the root owner.

- **No test walks into this repo** — EDITOR.simulator.SPICE (S06) now tests against its own frozen fixture `fixtures/full_matrix_sim.cir.gz`; its remaining mentions of `…/DATA.KICAD/SRC/Research/…` are provenance comments (`signal_path.py`, `examples/av_matrix.py`, `test_io_roundtrip.py:41`). Documented in README. Verified by grep of EDITOR.simulator.SPICE for `DATA.KICAD` (comments only).
- **Frozen and superseded, one generation kept** — README says the folder is frozen and superseded by EDITOR.simulator.SPICE; `Spice to dxf.htm`, `…1`, `…2` deleted (history keeps them), `Spice to dxf3.htm` (the A/V Matrix & Patch Visualizer) kept.
- **Chart.js pinned** — `index.htm` loads `chart.js@4.4.1/dist/chart.umd.min.js` (the 4.x line the unpinned URL resolved to).
- **Prototype server marked never-run** — `server.ts` header and README: do not run on a node (8080 is Storage-Portal's, no validation).
- **Kept by design: `full_matrix_sim.cir` beside its generator** — the record of the experiment; the consumer's tests have their own copy. PRINCIPLES.md.

## Delivered 2026-11-11 – 2026-11-12

From this repository's own commits (the commit message is the record):

- wiki: lanes, README and smoke result refreshed (wiki.py + smoke.py) (`461f8b5`)

## Releases
- **Released `2.0.0`, tag `v2.0.0`** (2026-11-01, ROAD-3452, the owner's V2) — no SDK pin; every manifest says 2.0.0; GitHub release `v2.0.0`.

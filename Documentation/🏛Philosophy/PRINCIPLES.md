# Principles — DATA.KICAD

Ecosystem rules are cited, not copied: [Method](../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Method/goldenrule.md).

← [Wiki home](../README.md)

| Principle | Kept by | Where it breaks |
|---|---|---|
| **Research is kept, not shipped.** A record of an experiment, versioned so it is not lost, deliberately in no image. | no `Docker/`, no workspace membership | — (`POD.THIN/OS/system/pipeline.json` places it at `PODS/POD.THICK/DATA/DATA.KICAD/SRC/Research/…`) |
| **Routing is a circuit.** A crosspoint is a switch with an on-resistance, so a routing table can be simulated and drawn, not only listed. | `SRC/Research/Node rendering - ki cad/generate_matrix.js` (`.model MatrixSW SW(...)`) | — |
| **Say what it is.** | README states there are no KiCad files here, and that the folder is frozen and superseded by EDITOR.simulator.SPICE | The repo name (and remote `APK.plugin.vendors.KICAD`) still says KICAD — renaming needs the owner (GitHub) and the root `pipeline.json` |
| **Frozen means one copy.** Only the last generation of a draft is kept in the tree; history keeps the rest. | `Spice to dxf3.htm` alone | — |
| **Research is never run on a node.** | `server.ts` header | — |
| **Generated output kept only as provenance.** `full_matrix_sim.cir` is `generate_matrix.js`'s output, kept beside its generator as the record; the editor's tests have their own frozen copy. | README | — |

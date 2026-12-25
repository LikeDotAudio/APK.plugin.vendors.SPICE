# Principles — DATA.KICAD

Ecosystem rules are cited, not copied: [Method](../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Method/goldenrule.md).

← [Wiki home](../README.md)

| Principle | Kept by | Where it breaks |
|---|---|---|
| **KiCad is a target.** What we write must open in KiCad 10 and be fit for the stock library; the rules are the KLC. | `SRC/Reference/KLC/`, `build_index.py` | The copy is a snapshot of 2026-11-07 |
| **Cite the rule, do not restate it.** | `klc-rules.json`; `KLC_RULES` in the generated module | — |
| **Generated files are not edited by hand.** | banner in the generated `klcRules.js` | — |
| **Research is kept, not shipped.** | no `Docker/`; `SRC/Research/` in no image | — |
| **Routing is a circuit.** | `generate_matrix.js` (`.model MatrixSW SW(...)`) | — |
| **Frozen means one copy.** Only the last draft stays in the tree. | `Spice to dxf3.htm` alone | That draft draws every stage as unused and writes no DXF file |
| **Research is never run on a node.** | `server.ts` header | — |

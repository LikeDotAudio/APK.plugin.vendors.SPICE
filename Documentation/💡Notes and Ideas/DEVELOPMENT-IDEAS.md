# Design ideas and directions — DATA.KICAD

← [Wiki home](../README.md)

Ideas that the code, its comments and its history show. Roadmap items live only in the root `Documentation/🛣Roadmap/roadmap.htm`.

- **KiCad as an interchange target.** The KLC copy exists so that code which writes symbols can be checked against the stock library's own rules, offline.
- **Rules as data.** Turning AsciiDoc titles into JSON lets a page show the rule name beside a finding.
- **Simulate the router.** The frozen experiment treated a crosspoint as a switch with on-resistance so that a route could be simulated and drawn. The maintained form of that idea is `EDITOR.simulator.SPICE`.
- **Keep the record, prune the drafts.** Three earlier converter drafts were removed on 2026-10-30; history keeps them.

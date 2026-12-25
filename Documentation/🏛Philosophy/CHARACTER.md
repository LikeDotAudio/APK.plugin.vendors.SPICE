# Character — DATA.KICAD

← [Wiki home](../README.md)

Half a reference shelf and half a museum case, each with a clear label.

## What it cares about

**Someone else's standard is kept whole and cited by number.** The script docstring: the softapps import the module "so code can cite a rule by id (\"KLC S4.2\") and the page can show its title" (`build_index.py`).

**A frozen sketch carries its own warning.** The head of `server.ts`:

> "FROZEN RESEARCH SKETCH (DATA.KICAD README): never run on a node. It binds :8080, Storage-Portal's port, trusts every JSON message it is sent and writes Dynamic_Matrix.cir into the cwd."

## Its voice

The research speaks in confident banners and comments about "full scale" that it did not reach: `const inputs = 8;  // Change to 30 for full scale` (`index.htm`). The later note is dry and exact.

## Odd choices

- **A crosspoint is a real switch with resistance:** `Ron=0.1 Roff=1Gig` (`generate_matrix.js`). The idea: a routing table can be simulated, not only listed.
- **10 939 lines of netlist are kept** as the record of what the generator made.
- **A placeholder server** writes: "Pretend we append the .SUBCKT matrix definitions and sources here" (`server.ts`).
- **The name outlived its contents.** The folder was "Vendors/kiCad" before it held any KiCad material; the KLC copy arrived on 2026-11-07.

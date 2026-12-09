# viva-compucell3d-studies

[![read-only workbench](https://img.shields.io/badge/read--only_workbench-live-2ea44f)](https://vivaworkbench.org/app/?data=https%3A%2F%2Fvivarium-collective.github.io%2Fviva-compucell3d-studies%2Fworkbench)

Studies and investigations built on [viva-compucell3d](https://github.com/vivarium-collective/viva-compucell3d)
(the [CompuCell3D](https://compucell3d.org) cellular-Potts engine). The simulator is
the standalone **engine-provider** package `pbg_compucell3d`, which lives in the
viva-compucell3d repo; this workspace holds only the **investigation content** and
pins the simulator per study for reproducibility.

This is the studies half of the viva-compucell3d sim/studies split (the same
inversion as `viva-munk` / `viva-munk-studies` and `viva-cpm` / `viva-cpm-studies`).

## Investigation

### `cpm-demonstrations`

Basic CompuCell3D (CPM / Glazier–Graner–Hogeweg) demonstrations, each driven by the
single `CompuCell3DProcess` wrapper with a different scenario configuration. Four
studies:

| Study | Composite | What it shows |
|---|---|---|
| `cell-sorting` | `pbg_compucell3d.composites.cell-sorting-demo` | Differential-adhesion cell sorting (two cell types segregate) |
| `chemotaxis` | `pbg_compucell3d.composites.chemotaxis-demo` | Secretion + diffusion + chemotaxis (responders migrate up a secreted gradient) |
| `growth-division` | `pbg_compucell3d.composites.growth-division-demo` | Volume growth + mitotic division (population expands geometrically) |
| `spheroid-invasion` | `pbg_compucell3d.composites.spheroid-invasion-demo` | Invasive growth morphology (rough, spreading front) |

Each `study.yaml` pins the simulator under `simulator: {package: viva-compucell3d, ref: "0.1.0", registry: git}`
and cites a real composite spec shipped by the pinned `pbg_compucell3d`.

> **Composite provenance note.** The studies originally cited `pbg_compucell3d.processes`
> (a module path, not a resolvable composite). The sim-side split authored one
> `*.composite.yaml` per scenario (`cell-sorting-demo`, `chemotaxis-demo`,
> `growth-division-demo`, `spheroid-invasion-demo`), each wrapping the same
> `CompuCell3DProcess` with the scenario-selecting config the schema supports. The
> specs ship and resolve; the authored configs are faithful to each study's
> documented mechanism. Reconciling them against each study's historical
> cc3d-4.6.0 metrics is a pending re-run under a conda `cc3d` environment.

## Run / browse

```bash
uv sync                                   # installs the pinned viva-compucell3d (Python) + workbench + discovery-engine
vivarium-workbench serve --workspace .    # browse the investigation, studies, and results
```

**Running the studies additionally needs the native CompuCell3D engine, `cc3d`,
which is a conda package (channel `compucell3d`), not a pip dependency:**

```bash
conda install -c compucell3d -c conda-forge "cc3d>=4.6"   # or use the viva-compucell3d repo's pixi env
```

The composite specs resolve from the pinned install without `cc3d`; **building and
running** a CPM composite invokes the `cc3d` engine.

## Relationship to the simulator

`pbg_compucell3d` is kept intact in [viva-compucell3d](https://github.com/vivarium-collective/viva-compucell3d)
(and gained the per-scenario composite specs); only this investigation moved here.
viva-compucell3d stays the engine-provider; this workspace *uses* it, pinned per study.

# COCOA

A model-counting (#SAT) solver package combining two complementary engines
behind a selection layer.

## Paper

COCOA is the solver accompanying the IJCAI 2026 paper:

> Konstantin Kutzkov.
> [**Complementary Branching for #SAT: Bounded-Degree Bounds and Faster #3-SAT**](https://ijcai.org/proceedings/2026/254).
> In *Proceedings of the Thirty-Fifth International Joint Conference on
> Artificial Intelligence (IJCAI 2026)*, Main Track, pages 2282–2290, 2026.
> DOI: [10.24963/ijcai.2026/254](https://doi.org/10.24963/ijcai.2026/254)

If you use COCOA in your work, please cite:

```bibtex
@inproceedings{kutzkov2026complementary,
  title     = {Complementary Branching for {\#SAT}: Bounded-Degree Bounds and Faster {\#3-SAT}},
  author    = {Kutzkov, Konstantin},
  booktitle = {Proceedings of the Thirty-Fifth International Joint Conference on Artificial Intelligence, {IJCAI-26}},
  pages     = {2282--2290},
  year      = {2026},
  doi       = {10.24963/ijcai.2026/254},
  url       = {https://doi.org/10.24963/ijcai.2026/254}
}
```

## Components

- **`cocoa/`** — the full-counting engine: separator branching (METIS) +
  clause branching + the canonical-key "anonymization" cache. Formerly
  `sharpsat-separator`. Full commit history is preserved.
- **`ganak-canonical/`** — a Ganak fork that is projection-capable and also
  supports the canonical-key cache (`--cachehash canonical`).
- **`portfolio/`** — the selection layer. `route.py` routes an instance to the
  better engine + flags; `ab_compare.py` runs head-to-head configuration A/B
  (e.g. identity vs canonical hashing) with a count-agreement soundness gate.
- **`third_party/`** — vendored METIS + GKlib source (the separator engine's
  dependencies), so a source checkout is self-contained.

## Build

```sh
./build.sh            # builds GKlib -> METIS -> ganak-canonical -> cocoa
```

Build order matters: `cocoa` links METIS/GKlib (from `third_party/`) and the
**static** SAT libraries (cryptominisat5, sbva, cadical, cadiback) produced by
`ganak-canonical`'s build. `build.sh` builds `ganak-canonical` with
`-DBUILD_SHARED_LIBS=OFF` so those deps are static.

Prerequisites: a C/C++ toolchain, CMake, `make`, GMP/GMPXX (and MPFR) — e.g.
`brew install gmp mpfr cmake` on macOS.

> **Network on first build:** `ganak-canonical` uses CMake FetchContent to
> download its SAT dependencies (cryptominisat, cadical, sbva, approxmc, arjun,
> treedecomp) the first time it is configured. A fully offline build would
> require vendoring those sources too (tracked as a follow-up).

Artifacts:
- `cocoa/build/sharpSAT` — the full-counting solver
- `ganak-canonical/build/ganak` — the projection-capable solver

## Usage

```sh
# Auto-route a single instance to the better engine:
portfolio/run.sh input.cnf

# Compare hash/engine configurations head-to-head (soundness-gated):
python3 portfolio/ab_compare.py -t 30 \
    --versions cocoa-identity cocoa-canonical ganak-identity ganak-canonical \
    path/to/cnfs/
```

See `portfolio/versions.py` for the configuration matrix and the per-component
READMEs for engine details.

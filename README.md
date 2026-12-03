# Does space form in a sharp change?

> **This repository is the archive and the evidence for paper 1.** It keeps every dated decision, every
> registered test with its reading, every result file and every idea that did not survive, including many that
> were later withdrawn. The hypothesis as it stands today, and the list of what was withdrawn, live in the
> working copy: [PhaseChangingReality](https://github.com/EmilySmithCreate/PhaseChangingReality). For what was
> matched against the published work, see [`REPRODUCTION.md`](REPRODUCTION.md).

Monte Carlo experiments on a published model of emergent geometry, testing one link in a personal
hypothesis: that our spacetime is a settled arrangement of something else, and that the change which
produced it was sharp, with a jump in energy: a bounded lump released. In the model it is the decay of a
stable-for-now arrangement over an activation wall, and a first-order transition in the thermodynamic sense is
not claimed for it (VISION claim 4 as reworded on 11 October 2026, Update 56; S2′; paper 1, "Not claimed").

This is a hobby project by a software engineer, not a physicist. Every run is pre-registered or
labelled exploratory; every setting that was run is reported; no physicist has reviewed any of it.
Nothing here is a claim about the real universe. The plain-language version of this page is
[`docs/public/did-space-snap-open_v1.html`](docs/public/did-space-snap-open_v1.html).

| Read this | For |
|---|---|
| [`docs/HANDOFF.md`](docs/HANDOFF.md) | the current state in one page: verdicts, corrections that must not be undone, what is running |
| [`VISION.md`](VISION.md) | the six claims, the success conditions (S1–S5, S2′), how this differs from the published programme, and every decision with its date |
| [`PREREGISTRATION.md`](PREREGISTRATION.md) | what each test would measure and what each outcome would mean, committed before its runs, with dated amendments |
| [`ASSUMPTIONS.md`](ASSUMPTIONS.md) | every assumption with a source or marked "Ours"; the observation log and dated corrections with the numbers |
| [`REPRODUCTION.md`](REPRODUCTION.md) | which published results were matched and which were not, with the exact files and one command |
| [`TASKS.md`](TASKS.md) | what is next, with acceptance tests and the two reproduction gates |
| [`docs/design/known_physics_plan.md`](docs/design/known_physics_plan.md) | the ladder towards claim 2: dimension, a speed limit, defect interaction |
| [`REFERENCES.bib`](REFERENCES.bib) | sources, each marked read-in-full / abstract-only / unread |
| [`CLAUDE.md`](CLAUDE.md) | working rules for AI-assisted sessions |

The current [reader manuscript](docs/papers/curled_torus/paper.pdf) and its
[plain-language edition](docs/papers/curled_torus/paper_plain_language.pdf) are deposited on Zenodo as a preprint,
with a copy of [`REPRODUCTION.md`](REPRODUCTION.md): [doi:10.5281/zenodo.24310341](https://doi.org/10.5281/zenodo.24310341)
(17 November 2026). A preprint is not peer reviewed, and no physicist has yet reviewed the results. The
[supplement](docs/papers/curled_torus/supplement.md) is in this repository only. To cite the work, see
[`CITATION.cff`](CITATION.cff). The
[measurement scope](docs/papers/measurement_scope.md) explains the limits shared by all summaries.

## The model

2D combinatorial quantum gravity (Kelly, Trugenberger and Biancalana 2019; Trugenberger 2025).
States are 4-regular bipartite graphs on N vertices in which no two vertices share more than two
neighbours (the hard-core rule); moves are edge switches; the energy is

    H = 16 (N − S) + 4 λ X,     S = squares,  X = Σ_e (S_e − 2)₊

with λ the knob between the two published settings: λ = 0 is the global term alone (cold phase:
isolated 4-cubes and other "baby universes"), λ = 1 is the full Ollivier curvature (cold phase: a
flat sheet), and the hard cap of two squares per edge is the λ → ∞ end. Observables: φ = S/N, the
surplus X, the square-count signature d(v) = 6 − q(v) (2 on a square torus, 1 on a tube, 0 on a 4-cube; these values alone do not certify geometry), and connectivity.

The hypothesis's own change is **order → order**: a *tube* (a torus with one side curled to length
4, sitting 4(λ − 1) per vertex above the flat sheet at λ > 1) opening into the sheet. The published
question is **disorder → order**: geometry forming out of a random graph. Both are measured here;
they are not the same question (VISION Updates 5 and 13).

**Naming.** Only λ = 1 is combinatorial quantum gravity; at any other λ the energy is not a curvature
(the model's author, 2026-09-24). The tube results are at λ > 1, so they are about a neighbour of his
model, not about his model, and are never described as "combinatorial (quantum) gravity".

## What has been done and tested

Pre-registered verdicts are in `PREREGISTRATION.md`; the numbers behind each are in `ASSUMPTIONS.md`.

| Test | Question | What was run | Verdict |
|---|---|---|---|
| **Gate A** | Does our kernel reproduce the published λ = 0 behaviour? | cooling/heating at N = 64, 96, 160 | **Passed**: jump 0.65 → 1.46, hysteresis ≈ 2 in g, cold phase ≈ N/16 baby universes (84–95 % of vertices) |
| **Gate B** | Does it reproduce Trugenberger (2025) Fig. 3 at N = 160? | both published variants, tempered | **Not reproduced**: agreement at both ends, up to 0.41 apart between g ≈ 2 and 6.3. The same runs match Kelly et al. (2019) Fig. 8a to rms 0.005, and the two published figures disagree with each other (0.62 vs 0.99 at g = 5). An open question for the authors, not a bug |
| **T4** ergodicity | Do the moves reach every state? | exhaustive enumeration, N ≤ 18 (1,785,021,235,200 labelled states at N = 18) | Switch moves connect every class, with and without the cap; exact averages reproduced. Unproven above N = 18 |
| **T5** tempering | Can the cold side be sampled? | N = 18 (vs exact), then N = 160 | Trustworthy down to g ≈ 3, where a single chain stopped at g ≈ 5 |
| **T6 control** (λ = 0) | Is the disorder → order change first order where it is known to be? | flat-histogram walks along φ, N = 48, 64, 96 | **FIRST ORDER**: latent heat 10.32 / 11.27 / 12.50 per point, barrier growing at 34 σ. Criterion 3 had to be repaired (it could never have returned "first order" here); the repair is recorded beside the verdict |
| **T6** (λ = 1, 1.25, 1.5) | Same question where the cold phase is a sheet | tempering along φ, N = 36, 64, 100, 4 replicas | **INCONCLUSIVE, final** (the author's decision): one hump at every λ, size and replica; finite sampled distributions do not establish a thermodynamic latent-heat bound. Criterion 3 cannot be read where the cold phase sits at H = 0, and the φ-cumulant replacement reads the hot edge instead of the transition |
| **T7** (λ = 1.25) | Is the tube → sheet change sharp? | 4 sizes × 2 seed sets × 30 decays, N = 64–192 | **TWO-STATE CHANGE** at N = 64, 96, 192: wait CV 0.76–1.19 (not proof of a memoryless process), ≥ 98.8 % of vertices at d ∈ {1,2} at half conversion, 85–99 % of the selected vertices in the largest connected component (not proof of a unique front), release εN−H_final with ε=4(λ−1), in two sharp steps via a 14-unit four-point remnant. N = 144 fails the energy gate on one decay |
| **T9** sealed | Bonfire, boil-off or slush? | 3 sizes × 7 bath sizes × 20 runs = 420 | **BONFIRE WITH A THRESHOLD**: 179 sheet-like, 154 melted-like, 87 in between, **0 stalled** by the registered count-based classifier; crossover C* ∈ (N/4, N/2] at every size (the original N/3.5 prediction used mean store energy as temperature; the corrected conditional estimate is [εN+s−U_graph(g_m)]/u(g_m), with u(3.5)≈3.024 for unit-spaced stores); energy conserved to the last unit in all 420 |
| **T10** leftover | Does the leftover grow with the space? | N = 64–288, fresh seeds, 80 runs | **ONE RING, HOWEVER LARGE**: 0.85–1.05 per box, slope indistinguishable from zero. The committed prediction failed |
| **T11** seam | Is the leftover where the front's two ends meet? | N = 64, 96, 70 boxes | **NEITHER**: its position is indistinguishable from uniform. Why exactly one is open |

Four more, added 22 September, on whether the model can hold a black hole, a pull back towards symmetry,
and space that is only stable for now. Two are exact arithmetic and two are exploratory runs.

| Question | How it was settled | Answer |
|---|---|---|
| Does anything lie **below** flat space, so that space could be storing energy? | exact; the hard-core rule forbids a triangle beside a square and two triangles on an edge, so every legal edge has curvature ≤ 0 (`general_chain.py`, Q18) | **No.** Zero is the floor with every kind of small loop allowed. Space is stable, and the cuboctahedron — the obvious lower candidate — is illegal |
| Do two leftovers **pull on each other**, as gravity would need? | exact, every separation on a 10 × 10 torus, λ = 1 and 1.25 (O22) | **Only by touching**: −16 when the damage overlaps, exactly 0 beyond. H is a sum of per-edge terms, so this is a theorem for any defects sharing no square. Gravity here, if any, must be entropic |
| Does concentrated energy **fold** space or **melt** it? | sealed boxes, budgets 0.5–16 per point, λ = 1.05–2.0, N = 144 and 160 (O20) | **Melts** at every budget and every λ, though folding is four times cheaper per square: there are far more ways to break a loop than to make one. Read O20's correction — melted is the random phase, which [T25] calls matter, and equilibrium heating randomises by construction |
| Left alone, does space **fold by itself**? | braces chain at four couplings (O21) | **No**: a cold sheet accepted no move at all; closed braced pieces survive exactly where the sheet does. Folding needs energy delivered |


Exploratory, and labelled so (`ASSUMPTIONS.md` section D and O1–O18): the first-exit Arrhenius approximation
(measured/predicted mean 0.98 over a ninetyfold range, with independently counted rates; pooled uncertainty is limited by shared seeds); the 12-unit globally available seed-energy threshold for leaving initial (S,X),
observed at N = 48–192 for 12,000 sweeps (not a guaranteed completed conversion); the leftover fixed by the energy released (predicted from a separate equilibrium
curve, matched to 0.003); labelled-vs-unlabelled counting (exact at N = 16, 18); and where the
released energy sits in the sealed end states (O18).

Two findings of our own, checked by computer and unreviewed: a **14-vertex baby universe** (the
incidence graph of the 7-point biplane) that ties with the 4-cube in energy at every λ, and a
**30-vertex closed piece** with H = 0 under the published prices for triangles and pentagons.

## What it adds up to

| Claim (VISION) | Status in the model |
|---|---|
| 1 — space is a settled arrangement of something deeper | Holds: geometry appears with nothing put in by hand; published work agrees |
| 2 — known physics comes back out | Untested: no time, no quantum behaviour. The ladder is planned in `docs/design/known_physics_plan.md` |
| 3 — X and space are two arrangements of one thing | Holds: sheet, tube and knot are the same edges rewired |
| 4 — the change was sharp, releasing a lump | Split by route: **INCONCLUSIVE** out of disorder at N ≤ 100; finite-run evidence for sharp changes in counting observables from the tube (T7). S2′ was written after four of its five parts were met, so T7 does not count as clearing it |
| 5 — a leftover remains | Holds, but small: one four-point remnant per box however large. The author's hypothesis that it is dark matter is recorded in VISION Update 16 and tested by TASKS T14 |
| 6 — the books balance | Holds by construction, and the construction survived 420 sealed conversions |

Not in the model, and now known to be absent rather than merely unmeasured: **any long-range force between
leftovers** (O22, exact). Whatever plays gravity here cannot be carried by the energy.

**Open decisions and gaps:** whether Kelly et al. (2019) Fig. 8a should replace Trugenberger (2025)
Fig. 3 as Gate B; the mechanism of the long detected waits (T38); the observed 200-sweep persistence edge is between λ = 1.35 and 1.40 at g=1.5, not an energetic spinodal; why a cold box ends
with exactly one remnant; and S5 — no physicist has read any of this. Correspondence with the model's authors is private and
is not kept in this repository.

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest                                                          # complete test suite
python scripts/run_cqg_sweep.py configs/cqg_first_look.json     # about 3 minutes
```

Then the pre-registered measurements, each `run` followed by its `analyse`:

```bash
python scripts/run_tube_decay.py   configs/t7b_lam125_n64.json  # T7: does the tube open sharply?
python scripts/analyse_t7.py       lam125 t7b t7c t7d
python scripts/run_sealed_tube.py  configs/t9_n64_CN.json       # T9: bonfire or slush?
python scripts/analyse_t9.py
python scripts/run_t6_tempering.py configs/t6c_lam125_n64.json  # T6: one hump or two?
python scripts/analyse_t6_phi.py   t6c_lam125_n64
```

Outputs: `results/<name>.csv` and `results/<name>.meta.json` (config, seeds, package versions). A
runner refuses to start if its output exists; while a run is in progress its rows go to
`<name>.csv.partial`. Re-running `configs/cqg_first_look.json` on a second machine (Windows against
Linux) reproduced its CSV byte for byte.

## Reproducibility rules

1. Every number comes from a config in `configs/` and a script in `scripts/`. No hand-edited data.
2. Seeds live in the config. Results are append-only, and the runners enforce it (`results.py`).
3. Predictions are committed to `PREREGISTRATION.md` before the runs that test them; amendments are
   dated, the original is left standing, and any rule changed after seeing data says so beside its
   verdict.
4. Whole parameter maps are published, not selected members.
5. Every analysis script that issues a verdict has known-answer tests (`tests/test_*_analysis.py`,
   `tests/test_t6_phi_binder.py`, `tests/test_t7_states.py`).

## Layout

```
src/graphity/cqg.py            the kernel: switch moves, energy, torus and melt starts
src/graphity/dimension.py      square-count signature d(v) and the pieces of a chosen set of vertices
src/graphity/connectivity.py   connected pieces, baby universes, 4-cubes
src/graphity/squares.py        the two smallest graph readers, shared by the modules above
src/graphity/small_graphs.py   every state at N ≤ 18: ergodicity and exact averages
src/graphity/tempering.py      parallel tempering across the coupling ladder
src/graphity/wang_landau.py    flat-histogram sampling, with the frozen-weight second stage
src/graphity/wl_ising.py       the 4×4 Ising check with an exactly known answer
src/graphity/sealed.py         sealed and leaky runs: a demon, or a bath of C stores
src/graphity/full_curvature.py slow exact reference with triangles and pentagons allowed
src/graphity/analysis.py       fluctuations, block bootstrap, autocorrelation time
src/graphity/results.py        result writer that never overwrites
src/graphity/{energy,mc,graphs}.py   parked: the Konopka graphity study
scripts/                       44 runners, analysers and plotters; one analyse_* per pre-registered test
configs/                       92 experiment definitions, each with its seeds and a _purpose
results/                       outputs, append-only
tests/                         156 tests
docs/HANDOFF.md                start here for the current state
docs/design/                   the model-X brief and the known-physics plan
docs/public/                   the plain-language write-up and a draft post
docs/parked/                   the menu study and the cosmological extension
docs/reading/                  walkthroughs of the sources (PDFs are local, not committed)
docs/figures/                  figures, each made by a scripts/plot_*.py
docs/published/                points digitised from published figures
```

## Limits

Toy sizes: at most 288 points, and the size comparisons reach 96 (disorder → order) and 192 (the
tube). The stand-in for X is a curled sheet, chosen by us; nothing here says X is a tube. Matter,
time and quantum behaviour are out of reach. One success condition (S2′) was written after the runs
that met most of it. Two pre-written rules had to be corrected after seeing the data they judged.
No physicist has reviewed any of it.

## Licence

MIT (see [`LICENSE`](LICENSE)). Anyone may use, copy, change and share the code and the documents,
for any purpose, provided the copyright notice stays with them. There is no warranty.

## Contributing

Pull requests are welcome from anyone. Only the owner merges into `main`. A pull request needs to
pass the tests (they run on every pull request) and follow [`CLAUDE.md`](CLAUDE.md): every
assumption sourced or marked "Ours", nothing in `results/` overwritten, and nothing described as a
finding before its gate has passed.

## Disclosure

Code and documents were drafted with Claude (Anthropic), with the 9 October paper and dependent-document review assisted by Codex (OpenAI) in conversation with the author. Physics
arguments marked "Ours" in `ASSUMPTIONS.md` have not been reviewed by a physicist. The curled-torus paper
was also revised after a review generated with ChatGPT (OpenAI); what it prompted is recorded in
`ASSUMPTIONS.md` (O42) and disclosed in the paper. On 6 October 2026 the programme's pages were revised after
three AI-generated reviews obtained by the author (one of them from Claude reading as a referee; the source of the
other two is not recorded); what each got right and wrong against the record, and what changed, is `ASSUMPTIONS.md`
(O103), and the author's decisions on them are VISION Update 44.

# Contributions — Team Brandon and Leo · Project 1 (synchronous FIFO, constrained-random)

> **AI disclosure:** AI was used to help finish this task.

**Members:** Brandon Zabawa (br223097) · Leo (e386446)
**Repo:** <https://github.com/BrandonZabawa/project-1-V-and-V>
**Track:** Project 1 — synchronous FWFT FIFO (`code/dut/fifo.sv`)
**Last updated:** 2026-11-29 · **Milestone:** M-final

---

## M1 — M-final (Project 1 has a single milestone)

We split the work by layer. I took the testbench, the stimulus, the coverage model, the mutation work and Q1 of the graduate extension. Leo took Q2.

| Member | What they owned | Evidence (commits / files / PRs) | Approx. share |
|--------|-----------------|----------------------------------|--------------:|
| Brandon Zabawa | Driver, monitor and reference-queue scoreboard (ported from my HW4 suite), the pre-edge sample point, the pyvsc transaction and constraints (ported from my HW5 suite), sequence profiles v1–v4, the coverage model, mutation runs and survivor analysis. Graduate extension Q1 (does closing coverage track finding bugs?) and the shared measurement engine. Finished and checked Q2, and ran the final verification on eustis. | `tb/`, `crv/`, `coverage_model/`, `FINDINGS.md`, `closure.md`, `extension/q1_coverage_vs_bugs.py`, `extension/detection_runner.py`, report §9; commits `0a3edd4` (suite imported into this repo), `708f133` (eustis results) | 50% |
| Leo | Graduate extension Q2 (how much does the seed matter?): the 20-seed, two-budget study, the mean and 95% interval, the lucky-seed check, and the directed-versus-CRV split. | `extension/q2_seed_spread.py`, `extension/study_statistics.py`, `extension/results/q2_*`, report §10 | 50% |

**Shared work:** Q1 and Q2 run off the same measurement (`extension/detection_runner.py`, where v4 seeds 1–5 feed both questions), so we planned the study together and agreed on the budgets and seed counts before running it.

**What slipped, and who picked it up:**
- Profile v3 left the reset-at-partial-occupancy bins open (`ai_log.md`, entry 4). I closed them in v4 with a constraint change, not a directed test.
- Leo had a heavy load from other commitments near the deadline, so I finished the Q2 analysis and checked its statistics against the per-seed data so it would be ready on time.

## M2 — not applicable (single-milestone project)

## M3 — not applicable (single-milestone project)

## M4 — not applicable (single-milestone project)

---

## Whole-project summary

| Member | Principal contributions | Overall share |
|--------|-------------------------|--------------:|
| Brandon Zabawa | Testbench, constrained-random stimulus, coverage model, mutation analysis, Q1, finishing Q2, and final verification | 50% |
| Leo | Graduate extension Q2 (how much does the seed matter?): scope and design of the 20-seed, two-budget study, the mean and 95% interval, the lucky-seed check, the directed-versus-CRV split, and the Q2 interpretation in report §10 | 50% |

**Three things we would each defend in an interview:**

1. We measured our constraints instead of trusting them. Three pyvsc constructs solved cleanly while shaping nothing, or the wrong thing (branch-local `dist`, bounded-field bias, a guarded reset field). We replaced each one with a construct whose distribution we measured (`ai_log.md`).
2. We found a survivor that no amount of stimulus could catch, because it lived between our sample points. A second sample point, justified by spec rule 3, closed it (`FINDINGS.md`).
3. Every coverage number reproduces from a seed and a command line (`crv/regress.py`, stimulus digests in `results/`), and the coverage gate fails the run if closure isn't reached. A final rerun on eustis on 29 Nov 2026 gave the same seed-1 digest and 100% coverage (`RESULTS.md`).

## Non-code contributions

| Member | Contribution | Where it shows |
|--------|--------------|----------------|
| Brandon Zabawa | Spec reading and the verification plan (requirements R1–R9, ambiguity table) | `vplan.md` |
| Brandon Zabawa | Final verification run on eustis: 3/3 pass, 100% coverage, seed-1 digest matches the saved evidence | `RESULTS.md` Part B; `REPORT.pdf` summary table |
| Leo | Q2 interpretation and the lucky-seed argument in the report | report §10 |

## AI assistance

| Where | Used for | Verified by | Where the verification shows |
|-------|----------|-------------|------------------------------|
| `crv/transactions.py` | drafting the constraint block | Brandon Zabawa | `ai_log.md` entries 1–3 (measured induced rates) |
| `coverage_model/model.py` | drafting the coverage model | Brandon Zabawa | `ai_log.md` entry 4; `results/convergence/summary.md` |
| `tb/` (HW4 scoreboard port) | porting and the pre-edge check | Brandon Zabawa | `ai_log.md` entry 5; `results/mutation/` |
| `crv/regress.py`, `extension/` scripts, report text | scripting and drafting | Brandon Zabawa | every number traced to `results/` |
| readability rewrite of `tb/`, `crv/`, `coverage_model/`, `test_fifo_p1.py` | renaming and restructuring, no behavior change | Brandon Zabawa | identical digests and coverage on all 30 regression runs (`ai_log.md` entry 6) |
| `extension/q1_coverage_vs_bugs.py` | drafting the Q1 analysis | Brandon Zabawa | `extension/results/crosscheck.json` (method agrees with the course harness) |
| `extension/q2_seed_spread.py`, `extension/study_statistics.py` | drafting the Q2 analysis and the interval math | Brandon Zabawa | `RESULTS.md` Part A (Q2 statistics recomputed separately from `extension/data/v4/`) |
| `RESULTS.md`, Q1/Q2 reruns | rerunning the analysis and drafting the results log | Brandon Zabawa | `RESULTS.md` Parts A and B |

---

## Attestation

- [ ] Every claim above can be traced to the repo history.
- [ ] This file was kept up to date during the project, not reconstructed at the end.
- [ ] Every member has read this file and agrees it is accurate.
- [ ] Each member has separately submitted their confidential peer eval.

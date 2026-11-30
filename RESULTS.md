# Test results log: Project 1 FIFO (Q1 and Q2)

> **AI disclosure:** AI was used to help with this work, including checking the code, rerunning the analysis, and drafting this log.

This file is meant to be edited. Part A records what was checked when the submission was added to this repo (2026-11-26). Part B is a blank template for your own run on eustis. Fill it in, then resubmit.

---

## Part A: checks run while adding the submission (2026-11-26)

### Environment

| Item | Value |
|---|---|
| Machine | Linux cloud container (not eustis) |
| Python | 3.13 with matplotlib 3.11, numpy 2.5, PyYAML 6.0, scipy 1.18 (scipy was used only for the separate cross-check) |
| Simulators | **None installed** (no Icarus, Verilator or cocotb) |
| Course packet | **Not present** (no `code/dut/fifo.sv`, no `code/lib/models` golden model) |

Because the DUT, the golden model and the simulators live in the course packet on eustis, the cocotb suite (`make SIM=icarus`) and the mutation harness **could not be run here**. They have to be run in Part B. Every check below works from the saved per-seed data in `extension/data/`, which those simulations produced.

### What was checked

| # | Check | Command | Result |
|---|---|---|---|
| 1 | Every Python file compiles | `python -m py_compile` on all `.py` files | **Pass**, no errors |
| 2 | Q2 analysis reruns | `python3 extension/q2_seed_spread.py` | **Pass**, exit 0; `q2_summary.json` and `q2_table.md` are byte-identical to the submitted files |
| 3 | Q1 analysis reruns | `python3 extension/q1_coverage_vs_bugs.py` | **Pass**, exit 0; `q1_summary.json` and `q1_table.md` are byte-identical |
| 4 | Stimulus histogram and corner bound | `python3 extension/stimulus_distribution.py` | **Pass**, exit 0; `stimulus_distribution.json` is byte-identical |
| 5 | Report numbers | `python3 docs/make_numbers.py` | **Pass**, exit 0; `docs/numbers.tex` is byte-identical |
| 6 | Separate check of the Q2 statistics | Recomputed straight from `extension/data/v4/seed_*.json` with numpy and scipy (`scipy.stats.t.interval`), without using the project's `study_statistics.py` | **Pass**: every mean, 95% interval, min, median, max and seed-1 value matches `q2_table.md` (table below) |
| 7 | Figures regenerate | the same scripts write `extension/figures/*.png/.pdf` | **Pass**: they render correctly. The bytes differ only because of the matplotlib version, so the original figures were kept to match `REPORT.pdf` |
| 8 | Submission zip builds | `scripts/make_submission_zip.sh` | **Pass**, 101 files and 711 KiB; it warns about the unfilled placeholders listed below |

### Q2 results (how much does the seed matter?), confirmed by the separate recomputation

Profile v4, seeds 1–20, 32 mutants (8 released + 24 of our own).

| Budget | View | Mean | 95% interval | Min | Median | Max | Seed 1 |
|---:|---|---:|---|---:|---:|---:|---:|
| 100 | CRV only, all | 27.80 | [27.05, 28.55] | 24 | 28 | 29 | 28 |
| 100 | CRV only, released | 7.80 | [7.61, 7.99] | 7 | 8 | 8 | 8 |
| 100 | Whole suite, all | 29.00 | [29.00, 29.00] | 29 | 29 | 29 | 29 |
| 100 | Total coverage % | 87.93 | [86.88, 88.98] | 83.10 | 88.03 | 93.43 | 86.39 |
| 2500 | CRV only, all | 29.00 | [29.00, 29.00] | 29 | 29 | 29 | 29 |
| 2500 | CRV only, released | 8.00 | [8.00, 8.00] | 8 | 8 | 8 | 8 |
| 2500 | Whole suite, all | 29.00 | [29.00, 29.00] | 29 | 29 | 29 | 29 |
| 2500 | Total coverage % | 99.84 | [99.71, 99.96] | 99.06 | 100 | 100 | 100 |

CRV-only score for each seed at 100 cycles (seeds 1–20): 28, 28, 24, 28, 26, 29, 29, 29, 29, 26, 28, 29, 29, 28, 28, 29, 24, 27, 29, 29.
At 2,500 cycles every seed scores 29/32.

**Takeaway:** the seed matters only at short budgets. At 100 cycles the CRV-only score ranges from 24 to 29. At the 2,500-cycle sign-off budget every seed gives the same score. Seed 1 sits at the median (28 at 100 cycles), so the reported score does not come from a lucky seed. The 3 mutants no seed ever finds are the ones `FINDINGS.md` explains: 2 change `rd_data` while the FIFO is empty, which the spec leaves undefined, and 1 behaves exactly like the original design.

### Q1 results (does closing coverage track finding bugs?)

These were rerun and match the submission exactly (`extension/results/q1_table.md`). Every findable bug is caught by cycle 400 on every seed. Cross coverage keeps closing until 1,600 to 3,200 cycles.

### Left to fill in before submitting

- `CONTRIBUTIONS.md`: team name, both NIDs, and Leo's work.
- `DEMO.md`: the demo recording link.

---

## Part B: runs on eustis (2026-11-29 and 2026-11-30)

Tester: Brandon Zabawa · Machine: eustis · Tools: Icarus Verilog 12.0 (stable), Verilator, cocotb 1.9.2, Python 3.12 (`/opt/course/cocotb-env`)

Repo location: `craft-vv-student/code/tb/fifo_p1` (cloned from `main`, then moved into the packet's `tb/` folder so `../../dut/fifo.sv` and `../../lib` resolve). Check 1 ran on 2026-11-29. Checks 2–8 ran on 2026-11-30 as one batch, with each command's full output saved to `~/p1_logs/`.

| # | Check | Command | Expected | What I saw |
|---|---|---|---|---|
| 1 | Full suite, Icarus | `make SIM=icarus` | `TESTS=3 PASS=3`, `COVER TOTAL 100.00%`, digest `9f792b79f86b6cf1` | **Pass.** `TESTS=3 PASS=3 FAIL=0 SKIP=0`; `COVER TOTAL 100.00% holes={}`; digest `9f792b79f86b6cf1` |
| 2 | Full suite, Verilator | `make SIM=verilator` | 3/3 pass, same digest | **Pass.** `TESTS=3 PASS=3 FAIL=0 SKIP=0`; `COVER TOTAL 100.00% holes={}`; digest `9f792b79f86b6cf1`, identical to Icarus |
| 3 | Seed replay | `SEED=7 make SIM=icarus` (run twice) | digest `c40273008eb7c833` both times | **Pass.** Both runs: digest `c40273008eb7c833`, `checked=2507`, `COVER TOTAL 100.00%`, 3/3 pass |
| 4 | Released mutant pool | `python -m craft_mutate.mutate --tb tb/fifo_p1 --pool tb/fifo_p1/mutants_released.yaml --sim icarus` (from `code/`) | 8/8 found | **Pass.** Clean RTL passes 3 tests; `found/total = 8/8 = 100.0%` (threshold 90%) |
| 5 | Stress pool | same, `--pool tb/fifo_p1/mutation/mutants_stress.yaml` | 21/24 found | **As expected.** `found/total = 21/24 = 87.5%`; survivors `empty_bypass_leaks_input`, `empty_reads_zero`, `full_from_pointers`, the same 3 that `FINDINGS.md` explains |
| 6 | Q2 rerun | `python3 extension/q2_seed_spread.py` | the Q2 table above | **Not run on eustis:** `ModuleNotFoundError: No module named 'matplotlib'` (the course environment doesn't include it). It reran in Part A with byte-identical output |
| 7 | Q1 rerun | `python3 extension/q1_coverage_vs_bugs.py` | matches `q1_table.md` | **Not run on eustis:** same missing matplotlib. It reran in Part A with byte-identical output |
| 8 | Submission zip | `scripts/make_submission_zip.sh` | writes `../fifo_p1_submission.zip` | **Pass.** 102 files, 698 KiB. It listed the placeholders still to fill (see above) |

### Check 1 in detail (`make SIM=icarus`, 2026-11-29)

| Test | Status | Sim time (ns) | Real time (s) |
|---|---|---:|---:|
| `test_t1_directed_smoke` (features F1–F9 at fixed vectors) | PASS | 441.00 | 0.07 |
| `test_t2_security_reset_race` (reset must beat a same-edge write or read) | PASS | 241.00 | 0.02 |
| `test_t3_crv_signoff` (constrained random, seed 1, profile v4, 2,500 cycles) | PASS | 25,051.00 | 84.58 |
| **Total** | **3/3 PASS** | 25,733.00 | 87.66 |

Occupancy over the run (count: cycles): `0:258 1:230 2:242 3:255 4:196 5:192 6:261 7:372 8:499`, so the FIFO was empty 10.3% and full 19.9% of the time.

Functional coverage, every group closed:

| Coverage group | Bins | % |
|---|---:|---:|
| `fifo.occ` | 9/9 | 100.00 |
| `fifo.op` | 4/4 | 100.00 |
| `fifo.pre_occ` | 5/5 | 100.00 |
| `fifo.outcome` | 8/8 | 100.00 |
| `fifo.data` | 5/5 | 100.00 |
| `fifo.wrap` | 2/2 | 100.00 |
| `fifo.wrap_occ_cls` | 5/5 | 100.00 |
| `fifo.rst_occ` | 3/3 | 100.00 |
| `fifo.rst_en` | 4/4 | 100.00 |
| `fifo.march` | 128/128 | 100.00 |
| `fifo.occ_x_op` (cross) | 20/20 | 100.00 |
| `fifo.wrap_x_occ` (cross) | 8/8 | 100.00 |
| `fifo.rst_x_en` (cross) | 12/12 | 100.00 |
| `fifo.illegal.I1`–`I4` (illegal-bin checks) | 4/4 | 100.00 |
| **Total** | | **100.00, no holes** |

### Runs 2–3 in detail

| Run | Simulator | Seed | Digest | Coverage | Tests | Real time (s) |
|---|---|---:|---|---:|---|---:|
| Verilator | Verilator | 1 | `9f792b79f86b6cf1` | 100.00% | 3/3 | 90.68 |
| Seed replay A | Icarus | 7 | `c40273008eb7c833` | 100.00% | 3/3 | 89.16 |
| Seed replay B | Icarus | 7 | `c40273008eb7c833` | 100.00% | 3/3 | 88.93 |

### Mutation runs in detail

**Released pool, 8/8 found:** `full_offbyone`, `empty_offbyone`, `ignore_full`, `ignore_empty`, `count_wr_dec`, `rd_data_wrptr`, `mem_corrupt`, `wrptr_wrap_early`.

**Stress pool, 21/24 found.** The 3 survivors match `FINDINGS.md`:

| Survivor | What it changes | Why the suite can't catch it |
|---|---|---|
| `empty_bypass_leaks_input` | while empty, `rd_data` shows `wr_data` | `rd_data` while empty is undefined by the spec, so no spec-based check may flag it |
| `empty_reads_zero` | while empty, `rd_data` is forced to zero | same: undefined behavior while empty |
| `full_from_pointers` | `full` derived from pointer equality plus a nonzero count | logically identical to the original, so no test can tell them apart |

The 87.5% on the stress pool is below the harness's 90% line only because 3 of these 24 mutants can't be caught by any spec-based check. Of the mutants that can be caught, the suite finds 21 out of 21.

Notes:

- On eustis, the seed-1 digest is the same under Icarus and Verilator, and the seed-7 digest is the same on both runs, so stimulus replays exactly across simulators and runs.
- The `DeprecationWarning: __int__ returned non-int (type ValueInt)` lines come from the course's installed pyvsc library under Python 3.12, not from this testbench. They don't affect the results.
- Each full-suite run took about 88–91 s of real time on eustis. The README estimates about 25 s, so the gap is likely the shared server's load. Nothing failed or timed out.
- To rerun Q1/Q2 on eustis, install matplotlib in your own user space first: `pip install --user matplotlib`.

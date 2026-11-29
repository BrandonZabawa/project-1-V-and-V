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

### Placeholders still to fill before resubmitting

- `CONTRIBUTIONS.md`: `<team name>`, both `<NID>`s, the `<%>` shares, Leo's `<his commits>` and `<add his other work…>`, and the whole-project summary lines.
- `DEMO.md`: the demo recording link.
- `CONTRIBUTIONS.md` says Leo owns Q2 and his Q2 files should be committed under his name. Update that row so it reflects who actually finished Q2, and keep it consistent with `git log` and the peer evals.

---

## Part B: run on eustis (2026-11-29)

Date: 2026-11-29 · Tester: Brandon Zabawa · Machine: eustis · Tools: Icarus Verilog 12.0 (stable), cocotb 1.9.2, Python 3.12 (`/opt/course/cocotb-env`)

Repo location: `craft-vv-student/code/tb/fifo_p1` (cloned from `main`, then moved into the packet's `tb/` folder so `../../dut/fifo.sv` and `../../lib` resolve).

```bash
source /opt/course/cocotb-env/bin/activate
cd craft-vv-student/code/tb/fifo_p1
make SIM=icarus
```

| # | Check | Command | Expected | What I saw |
|---|---|---|---|---|
| 1 | Full suite, Icarus | `make SIM=icarus` | `TESTS=3 PASS=3`, `COVER TOTAL 100.00%`, digest `9f792b79f86b6cf1` | **Pass.** `TESTS=3 PASS=3 FAIL=0 SKIP=0`; `COVER TOTAL 100.00% holes={}`; `SEED 1 PROFILE v4 CYCLES 2500 checked=2505 pre_edge=2504 digest=9f792b79f86b6cf1` (matches the expected digest exactly) |
| 2 | Full suite, Verilator | `make SIM=verilator` | 3/3 pass, same digest | not run |
| 3 | Seed replay | `SEED=7 make SIM=icarus` (run it twice) | digest `c40273008eb7c833` both times | not run |
| 4 | Released mutant pool | `just mutate fifo_p1` | 8/8 found | not run |
| 5 | Stress pool | `python -m craft_mutate.mutate --tb . --dut ../../dut/fifo.sv --pool mutation/mutants_stress.yaml --sim icarus` | 21/24 found | not run |
| 6 | Q2 rerun | `python3 extension/q2_seed_spread.py` | the table above | not run on eustis (rerun in Part A: identical output) |
| 7 | Q1 rerun | `python3 extension/q1_coverage_vs_bugs.py` | matches `q1_table.md` | not run on eustis (rerun in Part A: identical output) |
| 8 | Submission zip | `scripts/make_submission_zip.sh` | writes `../fifo_p1_submission.zip` | not run |

### Check 1 in detail (`make SIM=icarus`)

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

Notes:

- The seed-1 digest on eustis (`9f792b79f86b6cf1`) is identical to the one saved in `results/clean_icarus.log`, so the stimulus replays exactly.
- The run printed `DeprecationWarning: __int__ returned non-int (type ValueInt)` lines from inside the pyvsc library (`vsc/model/...`) under Python 3.12. They come from the course's installed pyvsc, not from this testbench, and do not affect the results.
- The suite took about 88 s of real time on eustis. The README estimates about 25 s, so a busy shared server explains the gap. Nothing failed or timed out.

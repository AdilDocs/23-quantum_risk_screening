# Quantum_risk_screening


1- Stage 1 (screening) builds a voltage-aware oracle for each hour on the 141-bus and 533-bus feeders, using LinDistFlow corrected by one AC sweep per hour. Grover search with exclusion then finds the critical outage states, BBHT certifies safe hours, and amplitude estimation (MLAE) estimates the LOLP.

2- Stage 2 (dispatch) runs a warm-start QAOA (WS-QAOA) sieve over the power-electronic devices (BESS inverter, SOP, PV-inverter Q, STATCOM). It uses n_q qubits and six transferred angles, and it sends only the B most frequent bit strings to the network model or AC power flow.


#Setup

1- Use Python 3.11 or newer (we tested on 3.13), then run `pip install -r requirements.txt`.

2- The feeders come from the `matpower` Python package (cases `case141` and `case533mt_hi`), so you don't need to download anything extra for them.

3- Download the OPSD time-series file `time_series_60min_singleindex.csv` (Open Power System Data, "Time series" package, 60-min resolution) and put it in a `data/` folder here. Then run:
   `python3 opsd_data.py data/time_series_60min_singleindex.csv`
   This writes `data/profiles.parquet`, which holds hourly load, PV and wind profiles for the four German TSO zones from 2015 to 2020. All network experiments read this file.

4- Run every script from this folder. Outputs go to `results/`, `tables/net/` and `figs/`.

#Quick check without re-running anything

1- The `results/` folder already holds the raw outputs we used in the paper.

2- `python3 make_paper_figures.py` redraws all the paper figures into `figs/` in a few seconds.

3- `python3 analyze_net.py <what>` rebuilds the tables (CSV and LaTeX) in `tables/net/`. `run_all.sh` has the exact arguments for each table.

#Running the experiments

1- `run_all.sh` runs everything in the right order. A full run takes many hours on a 4-core machine. You can also run each line on its own.

2- `exp20_network_screening.py 8,12,16`: screens every zone and year (2015-2020) at n = 8, 12 and 16 on both feeders. It reports critical sets, LOLP, and the cost of BF, MC-U, MC-P, G-exc and BBHT.

3- `exp22_large_scale.py ab`: screens at n = 24 on the extreme weeks, then runs full state-vector Grover with the network oracle at 20 to 26 qubits.

4- `exp4_qae.py`: LOLP estimation, comparing MLAE against Monte Carlo.

5- `exp26_label_validation.py`: checks the oracle's critical labels against AC power flow.

6- `exp27_scenario_reduction.py`: compares scenario reduction (K-means, K-means plus extremes, fast forward selection) against screening all 8,760 hours.

7- `exp21_net_dispatch.py` with `exp21b_transfer.py`: runs WS-QAOA dispatch against RS, SA, GA, PSO and TS (cold start and LP-seeded), greedy and LP rounding, all at equal budget B, for n_q = 8 to 24. `exp21b_transfer.py` trains the six transferred angles. `combine_dispatch.py` merges the runs into `dispatch_all.parquet`.

8- `exp25_ac_verified.py 10,14`: AC-verified dispatch, where every candidate is scored by AC power flow.

9- `exp28_pe_multiperiod.py`: converter-realistic, multi-period dispatch. It reuses the same angles with no retraining.

10- `exp29_reliability.py`: computes LOLP, LOLE, EENS, curtailment and SRI over four extreme weeks, with and without device scheduling.

11- `exp24_sensitivity.py ds`: sensitivity to lambda_V, DER hosting level, device rating and QAOA depth p.

12- `exp23_noise_backends.py`: runs Grover and WS-QAOA on six fake IBM backends, with readout mitigation and ZNE.

13- `exp9_penalty_circuit.py` then `exp30_timing.py`: `exp9_penalty_circuit.py` gives the circuit depth of the cost phase. `exp30_timing.py` measures the time per instance and projects the QPU time.

14- `exp21`, `exp27`, `exp28` and `exp29` accept `SMOKE=1` for a short test run. Setting `GRIDRISK_PLAIN_LDF=1` turns off the AC loss correction (plain LinDistFlow).

#Which script makes which figure and table

1- Fig. 1 (framework diagram) is drawn in LaTeX, so no code makes it.

2- Fig. 2, screening cost ratios: `exp20` then `make_paper_figures.py`, which writes `screen_speedup_8_12_16.pdf`.

3- Fig. 3, LOLP estimation (MLAE vs MC): `exp4_qae.py` then `make_paper_figures.py`, which writes `fig_qae_vs_mc.pdf`.

4- Fig. 4, P(optimum) vs budget B: `exp21` then `make_paper_figures.py`, which writes `dispatch_hit_e21.pdf`.

5- Fig. 5, mean Friedman ranks at n_q = 20, B = 16: `exp21` then `make_paper_figures.py`, which writes `fig_rank_nq20.pdf`.

6- Fig. 6, AC-verified dispatch: `exp25` then `make_paper_figures.py`, which writes `fig_ac.pdf`.

7- Fig. 7, sensitivity: `exp24` then `analyze_net.py sens` then `make_paper_figures.py`, which writes `fig_sens.pdf`.

8- Fig. 8, noisy backends: `exp23` then `make_paper_figures.py`, which writes `fig_noise.pdf`.

9- Table III, screening summary: `exp20` then `analyze_net.py screen 8_12_16`, which writes `screen_summary_8_12_16.csv`.

10- Table IV, scenario reduction: `exp27` then `analyze_net.py scenred`, which writes `scenred_e27.csv` and `scenred_truth_e27.csv`.

11- Table V, P(optimum) at B = 16: `exp21` then `analyze_net.py dispatch ...`, which writes `dispatch_hit_e21.csv`. The Friedman and Wilcoxon tests are in `dispatch_friedman_e21.csv` and `dispatch_wilcoxon_e21.csv`.

12- Table VI, AC-verified dispatch: `exp25` then `analyze_net.py ac`, which writes `ac_dispatch_budget_e25.csv` and `ac_dispatch_fixed_e25.csv`.

13- Table VII, converter-realistic dispatch: `exp28` then `analyze_net.py pe`, which writes `pe_multiperiod_e28.csv`.

14- Table VIII, reliability indices: `exp29` then `analyze_net.py rel`, which writes `reliability_e29.csv`.

15- Table IX, computation time: `exp30`, which writes `timing_e30.csv` and `timing_projected_qpu.csv`.

16- Results quoted in the text: oracle accuracy comes from `labels_e26.csv`. The n = 24 extreme weeks and the 20 to 26 qubit state-vector runs come from `extreme_weeks_e22.csv` and `statevector_e22.csv`.

#Notes on names

1- In the code and the raw result files, `case141` is the 141-bus feeder and `case533mt_hi` is the 533-bus feeder.

2- The method label "QAOA-WS sieve" in the raw files is the WS-QAOA sieve in the paper. `nq` is n_q.

3- The shared modules are `gridrisk.py` (feeder risk model and oracle), `netmodel.py` (LinDistFlow and AC sweep), `netdispatch.py` and `netdispatch_pe.py` (dispatch models), `dispatch.py` (WS-QAOA simulator), `baselines.py` (metaheuristics), `qgrid.py` and `grover_circuits.py` (Grover and BBHT), and `stats_tests.py` (Friedman/Nemenyi, Wilcoxon-Holm, bootstrap).

4- `exp5_qaoa.py`, `exp6_noisy.py` and `exp8_improvements.py` are helper modules that other scripts import. Keep them in the folder.

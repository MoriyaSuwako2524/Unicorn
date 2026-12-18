# Data behind the paper-plan slides (CM / HTDLH ML/MM)

Energies in kcal/mol; errors are SEM over 4 time blocks unless noted. Raw trajectories, labels and models stay on Pete (`/scratch/moriya/...`).

| File | Content |
|---|---|
| `cm_pmf_40ps_summary.csv` | CM barrier/ΔG per run and 10-ps block (MBAR): direct B3LYP QM/MM, B3LYP ML/MM, ωB97X-D ML/MM, ωB97X-D UMA+QEq |
| `pmf_levels_summary.csv` | Barriers with block SEM shown in `pmf_cm.png` / `pmf_htdlh.png` (both 40 ps) |
| `htdlh_pmf_40ps.csv` | HTDLH 40-ps PMF curves (umbrella integration), B3LYP and ωB97X-D ML/MM |
| `htdlh_pmf_wb97mv_rw_40ps.csv` | HTDLH ωB97M-V/def2-TZVPP reweighted PMF on 0.1-Å bins over the 40-ps ωB97X-D baseline |
| `pmf_dmlp_compare.csv` | Full model vs no ΔMLP, both enzymes, both levels (HTDLH full model 40 ps, no-ΔMLP 20 ps) |
| `level_ladder.csv` | ωB97X-D model → ωB97M-V/6-31+G* → ωB97M-V/def2-TZVPP → +DLPNO-CCSD(T) (FEP on the same frames, 40-ps baselines; HTDLH frames from the first 20 ps) |
| `dlpno_correction.csv` | DLPNO-CCSD(T)/def2-TZVPP correction, 30 frames each R/TS/P; best estimates |
| `dlpno_frames_energies.csv` | Per-frame DFT and DLPNO energies (180 frames) |
| `mlmm_speed_breakdown.csv` | s/step for QM/MM vs ML/MM and ML/MM split (MD / QMHub / ML), one 16-core Xeon Gold 6130F node, no GPU |
| `htdlh_qchem52_gradient_fd_check.csv` | Q-Chem 5.2 vs 6.3 vs finite-difference QM/MM gradients, HTDLH |
| `htdlh_al1_model_check.csv` | HTDLH active-learning round 1: old vs retrained model errors and DFT spot checks |
| `htdlh_pmf_wb97xd_al1.csv` | HTDLH PMF curves: B3LYP model, original ωB97X-D model, round-1 model (20 ps) |

## Headline numbers (Dec 17, 2026)

| | CM | HTDLH |
|---|---|---|
| B3LYP-D3(BJ)/6-31G* ML/MM barrier | 11.2 ± 0.1 (direct QM/MM 11.1 ± 0.1) | 7.4 ± 0.1 |
| ωB97X-D/6-31+G* ML/MM barrier | 18.8 ± 0.2 | 9.1 ± 0.2 |
| ωB97M-V/def2-TZVPP (reweighted) | 20.1 ± 0.4 | 11.6 ± 0.2 |
| + DLPNO-CCSD(T) best estimate | 20.6 ± 0.4 (ΔG −17.2) | 12.8 ± 0.4 (ΔG +8.2) |
| ML/MM speed-up vs B3LYP QM/MM (CPU) | 3.5× | 9.9× |

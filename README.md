# Numerical supplement

**Delayed aggregation and spatial selection by decaying modes in an actomyosin gel**

All observations in this archive come from deterministic numerical solutions of the one-dimensional periodic model in the manuscript. No experimental data are included. The archive contains six vector figures, 18 CSV files and their generating scripts. The calculations use Python with NumPy, SciPy and Matplotlib. The supplied Python code and documentation were developed with assistance from OpenAI's ChatGPT.

## Quick check

Run commands in the directory containing this file. The reference environment used Python 3.12.16 and the versions in requirements.txt. Use a fresh virtual environment if necessary.

    python -m pip install -r requirements.txt
    python verify.py

The second command checks the supplied numerical tables without integrating the evolution equations. It prints the table values in the paper, checks the bounds and strict increase of the coefficient ratio in exact rational arithmetic for 120 combinations of order and contractility, and reports errors from the refinement and phase tests. Run Python with assertions enabled.

To redraw just the figures from the supplied data, run

    python figures.py

## Full recalculation

Work in a fresh copy since this command rewrites the data and figures.

    python reproduce.py

The script runs the following commands in order, using a single BLAS thread for the small dense stress systems.

    python gel_delay.py --check
    python extended.py
    python trajectories.py
    python contamination.py
    python cancellation.py
    python third_wave.py
    python horizon.py
    python refinement.py
    python thresholds.py
    python figures.py
    python verify.py

Only the plotting and checking stages need the CSV tables. All simulations start from the initial Fourier coefficients. The predictions used for comparison are evaluated separately. For the cancellation experiments the leading coefficient is deliberately used to prescribe the initial fundamental as specified in Theorem 5.1. The nonlinear residual then emerges from the evolution.

The last digits can vary across platforms, library builds and ODE solver versions. The checks use the numerical thresholds reported in the article. If a repeat calculation marginally exceeds one of them, compare the affected rows and rerun at higher resolution before drawing conclusions. Near cancellation, roundoff in the effective first harmonic can be amplified strongly. The tests concern finite data and do not certify a PDE error bound.

## Files and experiments

| Program | Output under data/ | Contents |
| --- | --- | --- |
| gel_delay.py | times.csv, checks.csv | First-mode control, three principal pairs, (2,4) symmetry control, and refinement from 16 to 32 cosine modes |
| extended.py graph | critical.csv | Bracketed finite-horizon roots for (2,3) at (N,H) equal to (16,4) and (32,6) |
| extended.py even | bias.csv, tuned.csv, parameter.csv | Sweep of the imposed first cosine, quadratic cancellation, and variation of Pe |
| extended.py phases | phase.csv, phase_checks.csv | 60 non-even cases for zero imposed first harmonic and 6 refinement cases |
| trajectories.py | traces.csv, profiles.csv, pair37.csv | Full traces and first-passage profiles for (2,3), and a test at (3,7) |
| contamination.py | contamination.csv | A third damped wave of amplitude c times delta squared for the pair (2,5) |
| third_wave.py | third_wave.csv | Three damped modes at the limiting cancellation value, with no initial fundamental and two spectral resolutions |
| cancellation.py even | cancelled.csv | Leading-order cancellation for r = 1, 2, 3 with 24 and 32 modes |
| cancellation.py phases | cancelled_phases.csv | 24 non-even cases after leading-order cancellation |
| horizon.py | horizon.csv | 26 roots using the amplitude-dependent observation time at two resolutions |
| thresholds.py | thresholds.csv | Passage of the same profile through levels 0.6 and 0.2 and the time ratio in Section 7 |
| refinement.py | refinement.csv | 20 refined passage times with even data and 30 phase cases at amplitude 0.005 |

## Conventions and diagnostics

- The mean density is 1 and the period is 2 pi. The positive-frequency amplitudes satisfy u = Re sum a_k exp(ikx). The perturbation u is the density minus one. For real data the amplitudes are the cosine coefficients.
- The default contractility Pe is 3. The first-passage threshold in Section 6 is 0.2. The check for Section 7 also uses 0.6. All times are dimensionless. N is the maximum retained positive wavenumber. In a complex calculation both signs are included in the stress solve.
- T_nu and T denote the first passage of the density minimum. A blank time with hit = 0 indicates that the level was not reached by end_time. For the symmetry control the integration stops at 70. Blanks in the theoretical comparison columns indicate that no prediction is assigned for that case.
- The columns x_min_over_pi and x_pi give the location of the **minimum** divided by pi for even profiles. At passage the maximum is at the opposite point in the examples in Table 1. In phase tables x and xpred are trough angles in radians, and angular_error is the signed circular difference. The non-even solver brackets a unique minimum using a curvature bound near the event.
- In the halving_slope and slope columns, the value stored at amplitude d uses the runs at 2d and d. It is D(2d) in the paper. In particular use the row d = 0.005 for D(0.01). In Figures 5(a) and 6(b) the horizontal coordinate is 2d. The other amplitude axes show d.
- In times.csv the signed_K_est column retains the sign of the recovered fundamental. Figure 2(b) plots its absolute value. In cancelled.csv J_obs compensates for the predicted sign of the remaining term. The estimates are based on the computed signed first amplitude at passage.
- In critical.csv, absolute_b is the imposed first cosine coefficient estimated from the N = 32 finite-horizon root. Ratios divide it by delta squared. These fixed-time roots give a check at the sampled amplitudes. A fixed horizon biases the leading expansion as delta tends to zero. Figure 3 uses the variable horizons in horizon.csv. In bias.csv, c is b divided by delta squared. In contamination.csv, c instead scales the additional damped wave.
- The column rho_b124 in profiles.csv uses b = 0.000124. The norm in traces.csv is the Euclidean norm of the cosine coefficients, equal to the spatial L2 norm of the density perturbation divided by the square root of pi.

## Three damped waves in Section 5.6

Run `python third_wave.py` to recompute just this test. For r = 2 and 3 the initial cosine coefficients at modes 2 and 2r+1 are both delta. The coefficient at mode 3 is c_star times delta to the power r. All other positive modes, including mode 1, start at zero. The value c_star cancels the leading term only. The corresponding finite-amplitude critical curve involves an additional correction of order delta.

The columns c_star_exact and residual_exact give the two rational predictions for Pe = 3. The positive residual magnitude divided by delta to the power r+2 tends to the value recorded in residual. The column recovered estimates that coefficient from the signed first amplitude at passage, with its predicted sign removed. The diagnostic T_pred uses the leading logarithm and its additive constant. Both extrema were located independently by optimizing the computed cosine polynomial. The column slope uses amplitudes 2 delta and delta at the same r and resolution.

The 24-mode calculation uses relative and absolute tolerances of 1e-11 and 5e-17. The 32-mode calculation uses 2e-12 and 2e-18. For delta = 0.005 the computed slopes for r = 2 and 3 are 7.932 and 9.815, respectively. The limiting values are 8 and 10. The peak is at pi for r = 2 and at zero for r = 3. The largest difference in passage time between the two resolutions over all eight matched cases is below 3e-8 in the supplied runs.

## Finite-time roots in Sections 6.3 and 6.5

At each amplitude d, the horizon is H = 2 log(1/d). The routine integrates to H and then uses Brent's method to find a zero of the first harmonic. A positive scaling of the terminal value improves numerical conditioning without moving the zero. In horizon.csv, control distinguishes the parameter being varied.

- For r = 1 the control is b/d^2, bracketed on [0.26, 0.36]. The initial modes two and three have amplitude d. The initial first harmonic equals the root times d^2.
- For r = 2 and 3 the control is c, bracketed on [-1, 1]. The initial first harmonic is zero. The amplitude at wavenumber three equals the root times d^r. The other initial modes are two and 2r+1, each of amplitude d.
- The column root records the numerical parameter. The column initial_amplitude gives the corresponding Fourier amplitude being varied. The leading and predicted_shift columns are analytic predictions computed after solving for the root. The scaled difference (root - leading)/d is reported as shift_per_delta. Use N = 32 for Figures 3 and 6(a).
- The root tolerance is 2e-13 in the control variable. The maximum time step is 0.16. The field max_l1_at_steps gives the largest sum of absolute modal amplitudes over stored time steps and trial integrations in each search. This diagnostic concerns the sampled states only.

For a quicker calculation, use the optional commands below. Each job is a separate solve. The default is one worker.

    python horizon.py --jobs 4
    python refinement.py --jobs 4

## Resolution checks and the time difference in Section 6.5

The first 20 rows of refinement.csv cover both amplitudes of Table 1, at N = 32. The remaining 30 rows use N = 28, amplitude 0.005 and all five phases for each of the three orders with and without adjustment. The maximum time step is 0.1, the relative tolerance is 2e-12 and the absolute tolerance is 2e-18. The columns x_min and x_max are angles in radians. Both locations are computed independently from the final Fourier polynomial. The column curvature_ratio is the sum of k^2 times the absolute value of a_k for k at least two, divided by the absolute value of a_1 at passage. For the one-wave control the unused indices ell and r are set to zero.

Table 1 uses times.csv and pair37.csv for the first block, cancelled.csv at N = 24 for the second block and third_wave.csv at N = 24 for the third. The two phase datasets for comparison are phase.csv and cancelled_phases.csv. In each case use the unrounded CSV values. The refinement comparison uses the absolute time difference and the shortest angular distance. It provides a sensitivity check for the supplied cases.

To recover the difference between the two cancellation procedures, subtract T in cancelled.csv from T in third_wave.csv at matching N = 24, r and delta. The limits at Pe = 3 are twice the natural logarithm of J divided by the residual coefficient in third_wave.csv. These two procedures leave different residuals, even though their interaction orders and selected extrema agree.

## Two threshold measurements in Section 7

To check Eqs. (7.1) and (7.2), run the following command in this directory. The optional worker count can be omitted to run one solve at a time.

    python thresholds.py --jobs 4

This check uses all ten initial data families in Table 1. The three amplitudes are 0.02, 0.01 and 0.005. Each combination is run at N = 24 and N = 32 with the tolerances and maximum step recorded in thresholds.csv. In each of the 60 integrations Radau records the first downward crossing at 0.6 and continues to the first downward crossing at 0.2. T06 and T02 refer to those two times for the same trajectory.

The field gap equals T02 minus T06. For comparison the continuum prediction at Pe = 3 is 2 log(2) to leading order. The quantity time_increase at amplitude d is T02(d/2) minus T02(d). Divide it by gap at d to recover ratio. The last two quantities are blank at d = 0.005 because a run at d = 0.0025 would be needed. In this file the row at d records the ratio for d and d/2. This differs from the indexing of the halving_slope column in times.csv.

The q column gives the predicted exponent of the residual. Under halving, the coefficient b in the cancelled family is recalculated from the full leading term. For the third-wave family c_star is held fixed and the coefficient of mode three changes with d to the power r. The control uses a pure first harmonic and has q = 1. The ratio uses only event times. Its interpretation assumes identical material parameters across both runs and a fixed nonzero leading coefficient for the residual. It is undefined at exact cancellation.

For the (2,7) family with d = 0.01 at N = 32 the ratios are 3.9873 for the pair alone, 4.9709 with the imposed first harmonic and 4.9076 with the adjusting third wave. The corresponding predictions are 4, 5 and 5. These are finite-amplitude numerical checks. All simulations use the equations of the paper and no physical measurements.

## Figure map

| Figure | Vector file | Source tables |
| --- | --- | --- |
| 1 | figures/timecourse.pdf | traces, profiles |
| 2 | figures/delay.pdf | times |
| 3 | figures/critical.pdf | horizon, bias |
| 4 | figures/phase.pdf | phase |
| 5 | figures/cancellation.pdf | cancelled, phase, cancelled_phases |
| 6 | figures/third_wave.pdf | horizon, third_wave |

The general leading coefficient K for a pair (ell, r ell + 1) can be evaluated with constant(ell, r) in trajectories.py. The function coefficients(r, Pe) in cancellation.py returns K and J for ell = 2. Supply a fractions.Fraction value for rational Pe when exact arithmetic is desired.

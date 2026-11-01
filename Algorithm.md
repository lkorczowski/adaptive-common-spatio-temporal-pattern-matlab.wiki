# Algorithm

> Images on this wiki load from the repository's `master` branch (`pic/`).

This page explains why ACSTP exists, the model and every step of the algorithm with the paper's equations, the results reported in the paper, and where the code differs from the paper.

## Why ACSTP

![Target (TA) and non-target (NT) ensemble averages of four subjects: arithmetic average (white) vs. ACSTP (grey)](https://raw.githubusercontent.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/master/pic/fig2_ensemble_averages.png)
*Paper, Fig. 2. Arithmetic ensemble average (AEA, white panels) and ACSTP estimate (grey panels; the chosen subspace dimension is in brackets) of 80 target (top) and 400 non-target (bottom) sweeps for four subjects. The eye artifacts that survive averaging in subjects 8 and 10 (Fp1, Fp2) are removed by ACSTP. For clean subjects (7, 11) the two estimates are close. The shaded plots are the global field power.*

The ERP is usually estimated as the arithmetic mean of the sweeps (epochs) time-locked to the event. A single-sweep ERP is a few µV, while the ongoing EEG and artifacts are tens of µV, so the AEA:

- needs **many sweeps**, or a careful **manual rejection** of sweeps with artifacts;
- is **biased when ERPs overlap**, i.e. when the inter-stimulus interval is shorter than the ERP (fast odd-ball paradigms, BCI, eye-fixation potentials);
- ignores the **latency jitter** and the **amplitude variability** from sweep to sweep;
- treats every sweep the same, so a few sweeps with a blink or a movement can distort the average. This is what you see at Fp1/Fp2 in Fig. 2 above.

ACSTP keeps the averaging framework but adds a sharp spatio-temporal filter: a spatio-temporal PCA applied to data that has first been whitened by the noise covariance in space *and* in time. It also adapts a weight and a time shift for every sweep. The paper analyses 24 subjects **without any artifact rejection**. Compared to the AEA, it needs fewer sweeps for the same variability (Fig. 5 below). When the data are clean, the ACSTP estimate stays close to the AEA.

ACSTP is not a source separation method. The spatial and temporal patterns it finds (Fig. 4) maximize SNR. They should not be read as physiological sources.

## Model and algorithm

Notation follows the paper. `z = 1…Z` is the class (e.g. target / non-target), `k = 1…K_z` the sweep, `N` the number of electrodes and `T > N` the number of samples per sweep. All equation numbers refer to the paper.

### 1. Data model

For non-overlapping ERPs, sweep `k` of class `z` is a stereotyped response `Q_z` with its own amplitude `s_zk` and latency `t_zk`, plus noise (EEG, artifacts):

```math
X_{zk} = s_{zk}\, Q_z(t_{zk}) + N_{zk} \qquad (1.1)
```

For overlapping ERPs the whole continuous recording `X` (N × L samples) is modelled at once with Toeplitz "design" matrices `T_z` (T × L) that place each sweep, shifted and scaled, in the stream:

```math
X = Q_1 T_1 + \dots + Q_Z T_Z + N = Q\,T + N \qquad (1.2,\ 1.3)
```

Latencies and amplitudes are unknown, so ACSTP estimates a time shift `τ_zk` (integer, in samples) and a weight `σ_zk > 0` for every sweep, and works with the weighted, aligned sweeps

```math
X'_{zk} = \sigma_{zk}\, X_{zk}(\tau_{zk}) \qquad (1.4)
```

### 2. Ensemble average (unfiltered)

Without overlap, the weighted and aligned arithmetic mean is

```math
\bar X'_z = \frac{1}{K_z}\sum_{k} \sigma_{zk} X_{zk}(\tau_{zk}) \qquad (1.8)
```

With overlap, all class averages are estimated jointly by least-squares multivariate regression on the continuous data (extending Souloumiac & Rivet 2013):

```math
\left[\bar X'_1 \cdots \bar X'_Z\right] = X T^\top \left(T T^\top\right)^{-1}
\begin{bmatrix} j_1 I_T & & 0\\ & \ddots & \\ 0 & & j_Z I_T \end{bmatrix},
\qquad j_z = \frac{\sum_k \sigma_{zk}^2}{\sum_k \sigma_{zk}} \qquad (1.9)
```

When nothing overlaps, (1.9) reduces to (1.8) (paper, Appendix A). In the code this is `meanOverlap`: the weights sit on the non-zero diagonals of `T`, and the regression is used only when two consecutive epochs actually overlap.

### 3. CSTP: the bilinear filter (closed form)

**Noise covariances.** Spatial and temporal covariances are averaged over the single sweeps of *all* classes, so they hold the ongoing EEG and the artifacts, not only the evoked part:

```math
C_{(S)} = \frac{1}{\sum_z K_z}\sum_z\sum_k \mathrm{COV}(X_{zk}),\qquad
C_{(T)} = \frac{1}{\sum_z K_z}\sum_z\sum_k \mathrm{COV}(X_{zk}^\top) \qquad (1.12)
```

**Bilinear whitening.** With the eigen-decompositions `C_(S) = U Φ Uᵀ` and `C_(T) = V Ψ Vᵀ` (1.17):

```math
F_{(S)} = [\phi_1^{-1/2}u_1 \cdots \phi_Q^{-1/2}u_Q],\quad
F_{(T)} = [\psi_1^{-1/2}v_1 \cdots \psi_R^{-1/2}v_R] \qquad (1.18)
```
```math
G_{(S)} = [u_1\phi_1^{1/2} \cdots u_Q\phi_Q^{1/2}],\quad
G_{(T)} = [v_1\psi_1^{1/2} \cdots v_R\psi_R^{1/2}] \qquad (1.19)
```

`Q` and `R` drop only the near-null eigenvalues (see [differences](Algorithm#differences-between-the-code-and-the-paper) for the exact threshold).

**Spatio-temporal PCA of the whitened average.** Take the SVD

```math
\bar Z'_z = F_{(S)}^\top\, \bar X'_z\, F_{(T)} = \Pi_z W_z \Xi_z^\top \qquad (1.21,\ 1.22)
```

and keep the first `P_z` singular vectors (`Π̃_z`, `Ξ̃_z`). Filters and patterns are then

```math
B_z = F_{(S)}\tilde\Pi_z,\quad D_z = F_{(T)}\tilde\Xi_z,\quad
A_z = G_{(S)}\tilde\Pi_z,\quad E_z = G_{(T)}\tilde\Xi_z \qquad (1.23)
```

`B_z` (N × P_z) holds spatial filters and `D_z` (T × P_z) temporal filters. `A_z` and `E_z` are the matching spatial and temporal patterns, with `B_zᵀA_z = D_zᵀE_z = I`. This solves the bilinear SNR maximization (1.14) in closed form, without iterations. Without the whitening it would be a plain bilinear PCA.

![CSTP algorithm box from the paper](https://raw.githubusercontent.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/master/pic/cstp_algorithm_box.png)
*Paper, CSTP algorithm box (Section 1.2.8).*

**Filtered estimates.** The ACSTP ensemble average and the single-sweep estimates are

```math
\hat Q_z = A_z B_z^\top\, \bar X'_z\, D_z E_z^\top \qquad (1.10)
```
```math
\hat X_{zk} = A_z B_z^\top\, X'_{zk}\, D_z E_z^\top = A_z B_z^\top\,\sigma_{zk}X_{zk}(\tau_{zk})\, D_z E_z^\top \qquad (1.4,\ 1.5,\ 1.7)
```

In the code: `Xhat(:,:,k) = As{c}*Bs{c}'*W(k)*X(:,:,k)*Bt{c}*At{c}'`, where `X(:,:,k)` is the latency-corrected epoch.

| Paper | Code (`ACSTPstruct`) | Size | Meaning |
|---|---|---|---|
| `B_z` | `Bs{z}` | N × P_z | spatial filters |
| `D_z` | `Bt{z}` | T × P_z | temporal filters |
| `A_z` | `As{z}` | N × P_z | spatial patterns (scalp maps) |
| `E_z` | `At{z}` | T × P_z | temporal patterns (time courses) |
| `P_z` | `BestPz(z)` | scalar | subspace dimension |
| `σ_zk` | `Weights(k)` | 1 × K | sweep weights |
| `τ_zk` | `Latency(k)` | K × 1 | sweep time shifts (samples) |
| `Q̂_z` | `EAcstp(:,:,z)` | N × T | filtered ensemble average |
| `ϒ_z` (mask) | `Mask_Electrodes` × `Mask_Time` | — | spatio-temporal mask |

### 4. Choosing the subspace dimension with a mask

`P_z` must be large enough to keep the ERP and small enough to remove noise. The user gives a **mask** `ϒ_z`: the electrodes and time samples where the ERP of interest is expected (for a visual P300: parietal/occipital electrodes, about 50–550 ms). For each candidate `p`, the share of the filtered average that falls inside the mask is

```math
\mathrm{SNR}(p) = \frac{\lVert \Upsilon_z(\hat Q_z) \rVert_F^2}{\lVert \hat Q_z \rVert_F^2} \qquad (1.15)
```

The curve is smoothed with a 3-point moving average. `P_z` is the **highest** `p` at a local maximum that reaches at least 66 % of the global maximum (a "valid local maximum").

![Smoothed normalized SNR vs. subspace dimension for four subjects](https://raw.githubusercontent.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/master/pic/fig3_subspace_selection.png)
*Paper, Fig. 3. Smoothed, normalized SNR (1.15) as a function of the subspace dimension for subjects 8, 10, 7 and 11. Dashed line: 66 % threshold. Cross: absolute maximum. Circle: the chosen value (the highest valid local maximum).*

### 5. Sweep weights

Given the filters, each sweep gets the ratio of its filtered part to what the filter removes:

```math
\sigma_{zk} = \frac{\lVert A_z B_z^\top X_{zk} D_z E_z^\top \rVert_F}{\lVert X_{zk} - A_z B_z^\top X_{zk} D_z E_z^\top \rVert_F}
\qquad (1.16),\qquad \text{then } \sigma_{zk} \leftarrow K_z\,\sigma_{zk}/\textstyle\sum_k\sigma_{zk}
```

A sweep with a large artifact has a large denominator, so it gets a small weight. The weights are initialized as `σ_zk = 1/‖X_zk‖_F` and normalized to mean 1 within each class.

### 6. Sweep latency correction

This is Woody's method with three improvements: covariance instead of correlation, filtered data instead of raw data, and a leave-one-out average. For each sweep `k` and each shift `ε` in `[-E, E]`:

```math
\bar Y_{z(\backslash k)} = \frac{1}{K_z-1}\sum_{i\neq k} B_z^\top \Upsilon_z(\sigma_{zi}X_{zi}) D_z,\qquad
Y_{zk(\varepsilon)} = B_z^\top \Upsilon_z(\sigma_{zk}X_{zk}(\varepsilon)) D_z
```
```math
\tau_{zk} = \text{valid local maximum of } \mathrm{tr}\!\left(Y_{zk(\varepsilon)}\bar Y_{z(\backslash k)}^\top\right) \text{ with the smallest } |\varepsilon| \text{ (0 if none)}
```

This repeats until the shifts stop changing or a maximum number of iterations is reached. `E` (`LatencyCorr_max`) depends on the instrumental jitter and on the ERP studied. The paper used ±4 samples at 128 Hz.

### 7. ACSTP: putting it together

For every candidate subspace dimension `p`:

1. CSTP with all `τ_zk = 0` and `σ_zk = 1/‖X_zk‖_F`;
2. weight estimation (1.16);
3. time-shift estimation, using the mask and the weights just estimated;
4. CSTP again with these weights and time shifts, and compute `SNR(p)` (1.15).

Then pick `P_z` from the `SNR(p)` curve and return the step-4 filters, weights and time shifts for that `P_z`.

![ACSTP algorithm box from the paper](https://raw.githubusercontent.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/master/pic/acstp_algorithm_box.png)
*Paper, ACSTP algorithm box (Section 1.2.12).*

## Results reported in the paper

Data: 24 subjects, Brain Invaders P300 odd-ball (80 target and 400 non-target flashes per subject). 16 electrodes (FP1, FP2, F5, AFz, F6, T7, Cz, T8, P7, P3, Pz, P4, P8, O1, Oz, O2), referenced to the left ear-lobe. Notch-filtered at 50 Hz, band-passed 1–20 Hz with a zero-phase filter, downsampled from 512 to 128 Hz. **No artifact rejection.** Maximum time shift ±4 samples. Five masks covered all 24 subjects:

| Subjects | Mask electrodes | Mask time (ms) |
|---|---|---|
| 1, 8, 9, 10, 13, 15, 19, 20, 21 | Cz, P7, P3, Pz, P4, P8, O1, Oz, O2 | 50–550 |
| 6, 7, 22, 23 | FP1, FP2, AFz, F3, F4, Cz, P7, P3, Pz, P4, P8 | 50–550 |
| 2, 3, 5, 11, 14, 17, 18 | FP1, FP2, AFz, F3, F4, Cz, P7, P3, Pz, P4, P8, O1, Oz, O2 | 50–550 |
| 4, 12, 16 | Cz, P7, P3, Pz, P4, P8 | 50–550 |
| 24 | T7, Cz, T8, P7, P3, Pz, P4, P8 | 50–550 |

*(Paper, Table 1. The table says F3/F4, while the electrode list in the text says F5/F6.)*

![Spatial and temporal CSTP patterns for four subjects](https://raw.githubusercontent.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/master/pic/fig4_cstp_patterns.png)
*Paper, Fig. 4. The 16 temporal patterns (columns of `E`, time series) and spatial patterns (columns of `A`, scalp maps normalized to their maximum) for subjects 8, 10, 7 and 11. For subject 8, `P_z = 14`, so components 15–16 (very slow drifts) are removed. For subject 10, `P_z = 13`, so components 14–16 are removed; they peak at the frontal pole and are most likely eye-related.*

*Note: the paper's text (and Fig. 3) give `P_z` = 14 for subject 8 and 13 for subject 10, while the panel titles of Fig. 2 read ACSTP(15) and ACSTP(14) for their target class.*

![Bootstrap RMSE of AEA and ACSTP for all subjects](https://raw.githubusercontent.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/master/pic/fig5_bootstrap_rmse.png)
*Paper, Fig. 5. Variability of the estimators: mean and 3 SD of the RMSE over 600 bootstrap resamples, by bootstrap sample size (target: 40 down to 4 sweeps; non-target: 200 down to 20). Dark grey = AEA, light grey = ACSTP. Asterisk = significant difference (paired t-test, FDR q = 0.05). ACSTP has a lower RMSE in all subjects, and the gap grows as fewer sweeps are used.*

![Bootstrapped ERPs at AFz, Cz and Pz for subject 8](https://raw.githubusercontent.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/master/pic/fig6_bootstrap_butterfly.png)
*Paper, Fig. 6. 600 bootstrapped ERPs (thin lines), their mean and 95 % interval at AFz, Cz and Pz for subject 8, using a) 50 %, b) 20 % and c) 10 % of the sweeps. The eye artifact near 500 ms at AFz in the target class is strongly reduced by ACSTP, even with 8 sweeps. Note: the caption and the text put the target class on top, but the in-figure labels "TARGET"/"NON-TARGET" seem swapped; the artifact and the larger spread appear in the lower block.*

## Differences between the code and the paper

These come from reading `lib/ACSTP.m` next to the paper. Nothing was run, because no MATLAB licence was available.

- **Whitening threshold.** The paper keeps the eigenvalues larger than `λ₁(C_(S))/10⁶` (CSTP box; "one million times smaller" in Appendix B). The code keeps the leading eigenvectors until their cumulative eigenvalue sum reaches `(1 − 10⁻¹²)` of the total, separately for space and time.
- **Candidate subspace dimensions.** The paper scans `p = 2…N` and chooses in `{3,…,N−1}`. The code scans only the values in `SubspaceDim` (default `N` down to `N/2`). When the list has three or more values, it never picks the first or the last one; with exactly three it always takes the middle one (`findpeaks` only runs for more than three).
- **SNR used for `P_z`.** The paper uses the ratio of *squared* Frobenius norms (1.15). The code (`best_Pz`) uses the ratio of the norms themselves, so the 66 % threshold applies to the square root of the paper's SNR. The threshold is also taken relative to the largest SNR among the inner values of the list, not the global maximum. Normalization: the paper uses `(SNR − min)/max`, while the code subtracts the minimum only. The threshold is relative, so this second difference has no effect.
- **Fallback for `P_z`.** If there is no valid local maximum, the paper sets `P_z = N − 1`. The code takes the maximum of the smoothed SNR over the inner values of the list.
- **Latency search range.** The paper evaluates shifts in `{−E−1,…,E+1}` so that a peak at `±E` can be detected. The code evaluates `−E…E`, and `findpeaks` cannot return an end point, so shifts of exactly `±E` are never chosen.
- **Latency threshold.** The paper's "valid local maximum" uses 66 % of the global maximum. In `LatencyEstimation` the 66 % is relative to the highest peak of the (min-subtracted) covariance curve.
- **Latency mask.** The paper applies the mask (optionally) to both the leave-one-out average and the lagged sweep. The code masks only the lagged sweep. The leave-one-out average is computed from the current, already-shifted, weighted sweeps, without a mask.
- **Latency stopping rule.** The paper stops when `Σ_k |τ_zk| < E`, or after `i` iterations (suggested `i = 2E`). The code stops after at least two iterations when `mean_k |τ_new − τ_old| < E / K₁`, where `K₁` is the number of epochs whose label is non-zero, or after `MaxIterLatency` iterations (default 10).
- **Noise covariances.** These match (1.12): `cov` of each original, unweighted, unshifted epoch, averaged over all classes. The code also lets you use other segments (`EEG.NoiseTrigger`). The paper recommends random EEG segments when there are few sweeps (about 40 s of EEG is enough).
- **Regression average.** This matches (1.9), but the code builds the dense Toeplitz matrix and uses `pinv`, and turns the regression off when `Epoch_size × nb classes > 1024`. The paper notes that `XTᵀ` and `TTᵀ` can be computed without storing `T`, using sparse algebra. The code doesn't do that.
- **One `P_z` per class, but shared weights and latencies.** The paper runs the whole procedure per class. The code runs it once for all classes for each candidate dimension, chooses `P_z` per class, and then returns the `Weights` and `Latency` obtained with the `P_z` of the **last** class.
- **Global field power.** The paper (footnote 5) defines GFP as the average absolute amplitude across channels. `ACSTPshow` plots the RMS across channels and labels it µV².

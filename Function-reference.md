# Function reference


### `ACSTP`

```matlab
[Xhat, ACSTPstruct] = ACSTP(EEG, ACSTPoptions)
```

Both inputs are required. See [Known issues](FAQ-and-troubleshooting#known-issues) for why a call with only `EEG` fails.

**`EEG` (struct, continuous data)**

| Field | Size | Meaning |
|---|---|---|
| `Fs` | scalar | sampling rate (Hz) |
| `Channels` | samples × channels | preprocessed continuous EEG. It is converted to `double`, and transposed if it has more rows than columns. |
| `Trigger` | samples × 1 | zeros, with a non-zero value at the **first sample of each epoch**. Only the positions are used. You can also give a vector of sample indices, one per epoch: ACSTP then converts it and warns. |
| `EpochClass` | epochs × 1 | class label of each epoch, in the order of `Trigger` (e.g. 0 = non-target, 1 = target) |
| `NoiseTrigger` *(optional)* | samples × 1, or indices | epoch onsets used **only** for the noise covariances (1.12). Default: the same as `Trigger`. |
| `ElectrodesName` *(optional)* | 1 × channels cell | electrode labels, used in figures. Required by `ACSTPshow(...,3)`. |

Epochs start **at** the trigger: there is no pre-stimulus window. If you want a baseline period, move the triggers earlier and widen `Epoch_size` and `Mask_Time` to match (a comment in the code suggests this).

**`ACSTPoptions` (struct)**

| Field | Default | Meaning |
|---|---|---|
| `Epoch_size` | **required** | epoch length `T` in samples. It must be larger than the number of channels. |
| `LatencyCorr_max` | `0` | maximum time shift `E` in samples (±). `0` turns latency correction off. Each trigger sample `t` must satisfy `t > E` and `t + Epoch_size − 1 + E ≤` number of samples, with `E` = `LatencyCorr_max` (otherwise ERROR5/ERROR6). |
| `Mask_Electrodes` | all channels | channel indices of the mask. Used to choose `P_z` and in latency correction. |
| `Mask_Time` | `1:Epoch_size` | sample indices (within the epoch) of the mask |
| `SubspaceDim` | `N:-1:N/2` | candidate subspace dimensions, **in decreasing order**, each between 1 and N. Use one value to fix `P_z`, or four or more to let ACSTP choose (with three, the middle value is always taken). See [Known issues](FAQ-and-troubleshooting#known-issues) about exactly two values. |
| `MaxIterLatency` | `10` | maximum number of latency iterations |
| `computeClassLat` | all classes | the classes whose latencies are estimated. Latency correction is the slowest step, so skip the classes that don't need it. |
| `Weights` | `true` | `true`: estimate weights (1.16). `false`: all weights are 1. A K × 1 vector: use these weights as given (ACSTP warns). |
| `overlap` | `1` | `1`: regression average (1.9) when epochs overlap. `0`: always the arithmetic mean (1.8). The regression is turned off anyway when `Epoch_size × nb classes > 1024`. |
| `DISPLAY` | `0` | not implemented: it only prints a message. Use `ACSTPshow`. |

**Outputs**

- `Xhat` [N × T × K]: single-sweep estimates `A_z B_zᵀ σ_k X_k(τ_k) D_z E_zᵀ`, i.e. latency-corrected, weighted and filtered (1.7). The epochs are in trigger order.
- `ACSTPstruct`:

| Field | Meaning |
|---|---|
| `EA` | plain arithmetic ensemble average, N × T × Z, unweighted, unaligned, **no** overlap correction (the "AEA" of the figures) |
| `EAoverlap` | unweighted ensemble average from `meanOverlap`: regression (1.9) if the epochs overlap |
| `EAcstp` | ACSTP ensemble average `Q̂_z` (1.10), N × T × Z: weighted, aligned, overlap-corrected and filtered |
| `Bs`, `Bt`, `As`, `At` | 1 × Z cells: spatial filters, temporal filters, spatial patterns, temporal patterns for the chosen `P_z` of each class |
| `fullBs`, `fullBt`, `fullAs`, `fullAt` | the same, keeping all components (used for display, e.g. topoplots) |
| `BestPz` | chosen subspace dimension per class |
| `PzSNR` | the mask SNR for every tested `SubspaceDim` (last class), after 3-point smoothing and subtraction of its minimum (raw if only one value is tested) |
| `Weights` | 1 × K weights `σ_k` (mean 1 within each class); a K × 1 column of ones when `Weights = false` |
| `Latency` | K × 1 time shifts `τ_k` in samples (0 when not estimated) |
| `Class` | sorted class labels: the order of the 3rd dimension and of the cells |

### `ACSTPshow`

```matlab
ACSTPshow(EEG)                                  % check the data: overlap-corrected averages of classes 0 and 1
ACSTPshow(EEG, ACSTPoptions, ACSTPfilter)       % Type 1 (default)
ACSTPshow(EEG, ACSTPoptions, ACSTPfilter, Type)
```

| Call | What it draws |
|---|---|
| `ACSTPshow(EEG)` | the regression-based average (`meanOverlap`, 1 s epochs) of class 0 (red) and class 1 (blue), overlaid, all channels. Use it to check the data and to choose the masks. |
| `Type = 1` | four columns: AEA, ACSTP, AEA TA−NT, ACSTP TA−NT. Under each, the global field power, computed as the RMS over channels. |
| `Type = 2` | histograms of the latencies of NT and TA, and of all the weights |
| `Type = 3` | for each class, the temporal patterns `fullAt` and the scalp maps of `fullAs` (absolute values, normalized). **Needs EEGLAB.** |

Types 1–2 and the one-input call assume **two classes labelled 0 and 1**.

### `meanOverlap`

```matlab
[Emean, Class] = meanOverlap(E, Flash, Window, TAG, Weights, doregression)
```

Ensemble average of possibly overlapping epochs, (1.8)/(1.9). `E` is channels × samples (note: the transpose of `EEG.Channels`). `Flash` marks the epoch onsets (only the positions are used). `TAG` gives the class of each epoch, `Weights` the weight of each epoch, and `doregression` (default 1) allows the regression. It returns `Emean` (channels × Window × classes) and `Class` (sorted labels). `ACSTP` uses a nested copy of the same function. This file serves `ACSTPshow(EEG)` and direct calls.

### `plotEEG`

```matlab
h = plotEEG(sig, Scale, fs, LABELS, FontSize, Color, Marker, LineStyle, LineWidth)
```

Stacked plot of a channels × samples matrix (first channel on top, positive up). `Scale` is half the vertical space per channel. `fs` sets the time axis (default 128 Hz). `LABELS` are the channel names. All arguments after `sig` are optional; pass `[]` to keep a default.

### `installer`

Adds the repository root, `data/` and `lib/` (with their subfolders) to the MATLAB path, then prints its own help.

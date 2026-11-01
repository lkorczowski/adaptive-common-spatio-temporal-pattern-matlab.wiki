# FAQ and troubleshooting

These answers come from reading the code. The authors list known limitations in the code comments. For anything else, open a [GitHub issue](https://github.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/issues) with the full MATLAB error message.

## Frequently asked questions

**`Undefined function 'findpeaks'`**
You need the Signal Processing Toolbox. ACSTP calls `findpeaks` to choose the subspace dimension (when 4 or more values are tested) and in the latency correction (when `LatencyCorr_max > 0`). To avoid it, test at most 3 values in `SubspaceDim` (or a single value) and keep `LatencyCorr_max = 0`.

**ACSTP fails when I call `ACSTP(EEG)` without options.**
Always pass an `ACSTPoptions` struct with at least `Epoch_size`. The one-input call reads `ACSTPoptions` before checking whether it was given.

**`Index exceeds matrix dimensions` / empty index after the subspace search.**
Check `SubspaceDim`. It must be in decreasing order, between 1 and the number of channels, and contain **one** value or **four or more** (with three, the middle value is always taken). Exactly two values make the selection fail.

**`ACSTP ERROR4`/`ERROR5`/`ERROR6`: epoch size or delays too big for the first/last event.**
Every epoch, plus or minus `LatencyCorr_max` samples, must fit inside the recording. Drop the first/last events, pad the recording, or reduce `Epoch_size` or `LatencyCorr_max`.

**`ACSTP WARNING2: Size of EEG.Trigger not equals to nb samples`.**
You gave `EEG.Trigger` as a list of sample indices. ACSTP converts it, so this is fine if that was intended. Otherwise `Trigger` must have one entry per sample of `EEG.Channels`.

**`Subspace dimension (Pz) too high, estimated covariance matrix is lower rank`.**
The whitening dropped near-null eigenvalues (rank-deficient data, e.g. after average reference or ICA cleaning). Lower the values in `SubspaceDim`.

**`Warning negative SPATIAL/TEMPORAL eigenvalue(s)`.**
The noise covariance is ill-conditioned. Use more epochs or longer noise data (`EEG.NoiseTrigger`), high-pass the data (very low frequencies make the covariances ill-conditioned), or downsample.

**Warning: "number of classes (...) or length epochs (...) are too big, cancelled regression".**
The regression average is turned off when `Epoch_size × number of classes > 1024`, to limit memory use, and the arithmetic mean is used instead. Downsample, shorten the epochs, or accept the plain average when ERPs don't overlap much.

**The latency histograms of `ACSTPshow(...,2)` look wrong (or the call fails) with `LatencyCorr_max = 0`.**
With `LatencyCorr_max = 0` (the tutorial's setting) latency correction is off and all latencies are 0. The bin argument `-0:0` given to `hist` is then the scalar 0, which `hist` reads as a number of bins, so these panels are not meaningful. Look at `ACSTPfilter.Latency` instead. Only the classes in `computeClassLat` get latencies.

**`ACSTPshow(...,3)` errors.**
It needs EEGLAB (`readlocs`, `topoplot`) and `Standard-10-20-Cap81.locs` on the path (copy it from `data/loc/`). Your `EEG.ElectrodesName` must match labels in that file, and the layout has room for at most 16 scalp maps.

**I have more than two classes, or labels other than 0/1.**
`ACSTP` handles any labels, but `ACSTPshow` assumes classes 0 and 1. With more than two classes, see the multi-class caveats below. More than two classes was never tested by the authors.

**How do I choose the mask?**
From the plain average (`ACSTPshow(EEG)`). Include the electrodes and times where the ERP is clear, and exclude electrodes dominated by artifacts. See [Tutorial → Choosing the masks](Tutorial#choosing-the-masks-subspacedim-and-latencycorr_max).

**Can I use it for BCI classification?**
ACSTP uses the class labels of all epochs you give it to build the filters, so estimate the filters on training data only, then apply `As*Bs'*X*Bt*At'` to new epochs.

## Known issues

These come from reading the code. They have not been re-run.

- **`installer.m`** looks for `external/` and `scripts/` folders that are not in the repository. Nothing is added from them. MATLAB may print a warning about the missing folders. It also puts `lib/compatibility/smooth.m` on the path, which shadows the Curve Fitting Toolbox `smooth` if you have it.
- **Signal Processing Toolbox** (`findpeaks`) is required but not checked or bundled. Without it, ACSTP fails as soon as it tests 4 or more subspace dimensions, or when `LatencyCorr_max > 0`.
- **`ACSTP(EEG)` with one input fails.** `ACSTPoptions` is read (`isfield(ACSTPoptions,...)`) before the `nargin < 2` branch. That branch's defaults are also hard-coded for 16 channels at 128 Hz.
- **`SubspaceDim` with exactly two values** makes `best_Pz` return an empty index and ACSTP errors. Use one value, or four or more (with three, the middle value is always taken).
- **Several classes:** latency estimation uses the filters of the *last* class (`Bs(end)`, `Bt(end)`) for every class in `computeClassLat`. The returned `Weights`/`Latency` are those of the last class's best `P_z` (see [Differences between the code and the paper](Algorithm#differences-between-the-code-and-the-paper)). Also, the latency call passes `Bt(end)` where `At` is expected; `At` is not used inside, so this has no effect. The tutorial notes that more than 2 classes were never tested.
- **`ACSTPshow`** Types 1–2 and the one-input call hard-code two classes labelled 0 and 1. The one-input call also assumes `EEG.Channels` is samples × channels and 1-s epochs. Type 3 has room for 16 scalp maps, so it will error with more than 16 channels. It needs `Standard-10-20-Cap81.locs` on the path and electrode names found in that file.
- **Encoding.** `lib/ACSTPshow.m` is saved in Latin-1/Windows-1252 (the `µ` in figure annotations). MATLAB R2020a and later read source files as UTF-8 on every platform, Windows included, so there the `µ` displays garbled. This is cosmetic.
- **Console noise.** `MaxIterLatency` is assigned without a semicolon, so its value is printed. `DISPLAY` does nothing.
- **Off-by-one check:** for `NoiseTrigger`, an epoch that ends exactly on the last sample is rejected (`+Window` instead of `+Window-1`).
- **Toy data:** `EEG_ex.mat` is a MATLAB v7.3 (HDF5) file. Its first ~1,560 samples, before the first trigger, contain a very large filtering transient (up to ~6·10⁷). Epochs taken at the triggers don't touch it, but the tutorial's optional "random noise epochs" test (TEST1) can.
- **No license file** in the repository (see [Citation](Home#citation)).

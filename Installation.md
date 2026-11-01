# Installation

> Images on this wiki load from the repository's `master` branch (`pic/`).


- **MATLAB.** The old wiki says R2011b or later. The code is from 2015–2016, has no MEX files, and was tested by the author on Windows.
- **Signal Processing Toolbox**, for `findpeaks`. It is used to choose the subspace dimension (when you test 4 or more values) and in the latency correction (when `LatencyCorr_max > 0`). It is not bundled.
- **Curve Fitting Toolbox `smooth`:** not needed. A copy of `smooth.m` ships in `lib/compatibility/`.
- **EEGLAB (optional).** Only `ACSTPshow(...,3)` needs it, for the topographic maps (`readlocs`, `topoplot`). Electrode location files are in `data/loc/`. Put them on the path or copy them to EEGLAB's location folder.
- GNU Octave has not been tested.

**Install**

```matlab
% 1. download or clone https://github.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab
% 2. in MATLAB, from the repository folder:
installer        % adds the repository root, data/ and lib/ (with subfolders) to the path
```

You can also do it by hand: `addpath(genpath('lib')); addpath(genpath('data'));`.

## Quick start

```matlab
installer
load('EEG_ex.mat')                       % toy P300 data: struct EEG

opt.Epoch_size      = EEG.Fs;            % 1 s epochs (128 samples)
opt.LatencyCorr_max = 0;                 % no jitter correction (try 4)
opt.Mask_Electrodes = [7 9 10 11 12 13 14 15 16];          % Cz P7 P3 Pz P4 P8 O1 Oz O2
opt.Mask_Time       = floor(0.05*EEG.Fs):ceil(0.55*EEG.Fs); % ~50-550 ms
opt.SubspaceDim     = 16:-1:10;          % candidate P_z, in decreasing order
opt.computeClassLat = 1;                 % jitter correction for targets only

[Xhat, ACSTPfilter] = ACSTP(EEG, opt);   % Xhat: filtered epochs [16 x 128 x 480]

figure; ACSTPshow(EEG, opt, ACSTPfilter)     % AEA vs ACSTP, TA, NT, TA-NT
figure; ACSTPshow(EEG, opt, ACSTPfilter, 2)  % latency and weight histograms
```

This is what `tutorial/script_ACSTP_test.m` does. [Tutorial](Tutorial) explains each line. The figure below was produced by the author with `ACSTPshow` on this dataset:

![ACSTPshow output on EEG_ex.mat: AEA vs ACSTP for target (blue) and non-target (red), and TA-NT difference](https://raw.githubusercontent.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/master/pic/1output.PNG)
*`ACSTPshow(EEG, ACSTPoptions, ACSTPfilter)` on `EEG_ex.mat` (author's figure, `pic/1output.PNG`). Columns: AEA, ACSTP (chosen P_z in brackets), AEA TA−NT, ACSTP TA−NT. Blue = target, red = non-target. The blink around 550 ms at FP1/FP2 in the target AEA is gone in the ACSTP estimate. Bottom: global field power.*

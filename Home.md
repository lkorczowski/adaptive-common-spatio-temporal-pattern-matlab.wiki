# ACSTP — Adaptive Common Spatio-Temporal Pattern

**ACSTP** is a MATLAB method to estimate **Event-Related Potentials (ERPs)** from continuous EEG (or MEG) when the data are noisy, contain artifacts such as blinks, and the ERPs may overlap in time. It is a companion to the arithmetic ensemble average (AEA). It needs fewer sweeps and no manual artifact rejection, and when the data are clean it stays close to the AEA.

In one call, `ACSTP`:

- averages the epochs with a **regression** that corrects for **overlapping ERPs** (short inter-stimulus intervals);
- applies a **bilinear spatio-temporal filter** (CSTP, closed form) and picks its **subspace dimension automatically** from a spatio-temporal mask that you choose;
- corrects the **latency jitter** of each sweep (improved Woody method);
- **weights each sweep** by an SNR estimate, which down-weights the sweeps hit by artifacts.

![ACSTPshow output on the toy dataset: AEA vs ACSTP for target (blue) and non-target (red)](https://raw.githubusercontent.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/master/pic/1output.PNG)
*`ACSTPshow` on the toy dataset `EEG_ex.mat`: arithmetic average (AEA) vs. ACSTP, target (blue), non-target (red), and their difference. The blink near 550 ms at FP1/FP2 in the target AEA is removed by ACSTP.*

## Where to go

| Page | What you find there |
|---|---|
| [Installation](Installation) | requirements, install, quick start |
| [Tutorial](Tutorial) | step-by-step walkthrough of `tutorial/script_ACSTP_test.m`, preparing your own data, choosing masks and parameters |
| [Algorithm](Algorithm) | why ACSTP, the model and all equations, paper results, code-vs-paper differences |
| [Function reference](Function-reference) | every input, option and output of `ACSTP`, `ACSTPshow`, `meanOverlap`, `plotEEG` |
| [FAQ and troubleshooting](FAQ-and-troubleshooting) | common errors, known issues |

## Quick start

```matlab
installer
load('EEG_ex.mat')
opt.Epoch_size      = EEG.Fs;                                % 1 s
opt.LatencyCorr_max = 0;                                     % jitter correction off
opt.Mask_Electrodes = [7 9 10 11 12 13 14 15 16];            % Cz P7 P3 Pz P4 P8 O1 Oz O2
opt.Mask_Time       = floor(0.05*EEG.Fs):ceil(0.55*EEG.Fs);  % ~50-550 ms
opt.SubspaceDim     = 16:-1:10;
[Xhat, ACSTPfilter] = ACSTP(EEG, opt);
figure; ACSTPshow(EEG, opt, ACSTPfilter)
```

## Requirements

MATLAB with the Signal Processing Toolbox (`findpeaks`). EEGLAB is optional, only for topographic maps. See [Installation](Installation).

**Keywords:** EEG · MEG · ERP · P300 · ensemble average · artifact removal · spatio-temporal filtering · latency correction · single-trial · trial weighting · overlapping ERPs · BCI · MATLAB

## Citation

If you use the code, please cite:

> M. Congedo, L. Korczowski, A. Delorme, F. Lopes da Silva, **"Spatio-temporal common pattern: A companion method for ERP analysis in the time domain"**, *Journal of Neuroscience Methods* 267:74–88, 2016. [doi:10.1016/j.jneumeth.2016.04.008](https://doi.org/10.1016/j.jneumeth.2016.04.008) · [hal-01343026](https://hal.science/hal-01343026) · [PDF](https://hal.science/hal-01343026/document)

```bibtex
@article{congedo2016acstp,
  title   = {Spatio-temporal common pattern: A companion method for {ERP} analysis in the time domain},
  author  = {Congedo, Marco and Korczowski, Louis and Delorme, Arnaud and Lopes da Silva, Fernando},
  journal = {Journal of Neuroscience Methods},
  volume  = {267},
  pages   = {74--88},
  year    = {2016},
  doi     = {10.1016/j.jneumeth.2016.04.008},
  url     = {https://hal.science/hal-01343026}
}
```

Code by Louis Korczowski (GIPSA-lab, Grenoble), 2015–2016. Contact: louis.korczowski@gmail.com. Issues and questions: [GitHub issues](https://github.com/lkorczowski/adaptive-common-spatio-temporal-pattern-matlab/issues).

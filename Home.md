% Compute the Adaptive Common Spatio-Temporal Pattern Filter (ACSTP) from the
% continuous recording EEG.
%
%%%% INTRODUCTION :
% Features (effects):
% -Regression-based trials averaging (reduce the effect of overlapping ERP)
% -Automatic Subspace reduction (find the best subspace to reject the
% artifacts while keeping the maximum of useful information)
% -Automatic Jitter Correction at the trial level (ERP peaks are sharper)
% -Automatic Trial Weighting (Amplitude correction and rejection of high-energy
% trials often related to artefacts)
%
% Results :
% -less trials required to have a clean ERP estimation
% -removal of artifacts such as EMG, EOG, blink, ... that could have distorded the
% real shape of the ERP with the standard Arithmetic Ensemble Average (AEA).
% -estimation of linear spatio-temporal filter maximizing the signal noise
% ratio of the evoked potential(s) according to some user-defined masks
% (see below).
%
% Critical parameters required from the user and information :
% -a well-chosen temporal mask for the evoked potential of interest
% -a wel-chosen spatial mask for the evoked potential of interest
% The estimated ERP epochs Xhat are returned such as :
% for X the EEG epochs with corrected latencies and with weights W, the ACSTP filter, does:
% Xhat(:,:,k)=As*Bs'*W(k)*X(:,:,k)*Bt*At';
%
% Actual limitations and advices :
% -while the code was heavely tested by the authors, it is still an ongoing
% work and bugs will happen. Please contact us if you have troubles to make
% it works for your data. (louis.korczowski@gmail.com)
% -we recommand to downsample your signal to remove most of the
% non-informative frequencies (e.g. Fs=128Hz should be fine for most ERP
% studies).
% -temporal filter cut-off frequencies should be considered with care as it can distord the
% waves. Unfortunately, this method heavely relies on empirical covariance
% matrices and low-frequencies implies often ill-conditionned
% covariances matrices on short epochs. The ACSTP has shown succesful
% results on zero-phase distorsion band-pass filtered data between [0.5-30] Hz.
%
% *** History: 11-Nov-2015
% *** Author: Louis KORCZOWSKI, GIPSA-Lab, 2015
% *** Related work: M. CONGEDO, L. KORCZOWSKI, A. DELORME, F. LOPES DA
% SILVA "Spatio-Temporal Common Pattern a Reference Companion Method for
% ERP Analysis", 2016
% *** Version: 0.9
% *** Contact: louis.korczowski@gmail.com
% *** Website: louis-korczowski.org
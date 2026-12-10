---
abstract: Functional near-infrared spectroscopy (fNIRS) is widely used in brain function
  monitoring, cognitive assessment, and brain-computer interface applications because
  it is noninvasive, portable, and suitable for naturalistic experimental scenarios.
  However, fNIRS signals are easily contaminated by motion artifacts, random noise,
  and baseline drift, which reduces the reliability of subsequent brain activity analysis.
  To address this problem, this paper proposes a wavelet-prior-guided local-global
  convolutional neural network–Transformer framework for continuous fNIRS waveform
  denoising. In the proposed method, raw dual-wavelength optical intensity signals
  are first converted into oxygenated and deoxygenated hemoglobin concentration-change
  sequences using the modified Lambert-Beer law. Supervised training samples are then
  constructed through a sliding-window strategy. Preprocessed fNIRS signal windows
  are used as pseudo-clean references, while degraded inputs are constructed by adding
  synthetic disturbances, including simulated motion-like artifacts. The model uses
  wavelet transform to enhance multiscale signal priors, convolutional neural networks
  to capture local artifact patterns, and Transformer modules to model long-range
  temporal dependencies. Experimental results under a subject-wise evaluation protocol
  show that the proposed method achieves a root mean square error of 0.1082, a correlation
  coefficient of 0.9891, and a signal-to-noise ratio improvement of 3.2443 decibels.
  Ablation results further confirm the complementary contributions of wavelet prior
  enhancement, local feature extraction, global temporal modeling, and the composite
  loss function. These findings suggest that the proposed framework is effective for
  continuous fNIRS waveform recovery under pseudo-clean supervised conditions.
authors:
- Hao Yang
- Baojiang Li
- Lingyue Zhang
- Haiyan Wang
- Manliang Cao
categories:
- octamon
date: '2026-12-10'
doi: 10.1088/1361-6501/aec97b
featured: false
projects:
- brain-computer-interfaces
publication: '*Measurement Science and Technology*'
publication_types:
- '2'
publishDate: 2026-12-10 12:12:11.131837+00:00
tags: []
title: A Wavelet-Prior Guided Local-Global CNN-Transformer Framework for fNIRS Signal
  Denoising

---

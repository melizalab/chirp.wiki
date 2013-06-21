The pitch tracking algorithm used by **chirp** combines three separate algorithms:

1. Time-frequency reassignment spectrographic analysis

2. Harmonic template matching

3. Bayesian particle filtering

Harmonic sounds are defined by a distribution of spectral energy with peaks at integral multiples of some fundamental frequency. On a logarithmic scale, the harmonic peaks are separated by a constant distance (\(\theta, \theta + \log 2, \theta + \log 3,\ldots\) where \(\theta\) is the pitch or fundamental frequency). An estimate of the pitch can be obtained by calculating the spectrum on a logarithmic frequency grid and cross-correlating it with a harmonic template. For nonstationary signals, the spectrum is typically calculated in short, overlapping analysis windows, yielding a spectrogram or short-time Fourier transform (STFT), and the pitch can be calculated in each window (\(\theta_t\)) to observe how it changes in time.

An alternative to the STFT is the time-frequency reassignment spectrogram (Auger and Flandrin, 1996), which can achieve arbitrarily high spectral and temporal precision, though it is still subject to the inevitable time-frequency tradeoff in resolution (i.e. when two or more acoustic components are close or overlap spectrotemporally). An additional advantage to the reassignment spectrogram for this application is that spectra can be calculated on a logarithmically spaced frequency grid and thus directly compared to the harmonic template.

The harmonic template is a ideal spectrum constructed from a synethesized pulse train. The Fourier transform of a this pulse train has logarithmically spaced peaks, and when this spectrum is cross-correlated against the signal spectrum the largest overlap will occur when the template has been shifted so that its fundamental frequency is at \(\theta\). However, the template will also match well when the shift is equal to \(\theta/2\), \(2 \theta\), and so forth, an error called pitch doubling. For high-quality, noise-free recordings the maximum of the cross-correlation will be at the true fundamental frequency, but in field recordings there is often substantial noise at low frequencies and interference from environmental sources, which can obscure the fundamental frequency and lead to a large number of pitch doubling errors.

As described by Wang et al. (2000), the harmonic template can be adjusted to reduce these errors. The area under each peak of the template is normalized and then scaled to decrease exponentially with each successive peak, to reduce the contribution of higher harmonics. Negative peaks can also be added to the template between the positive ones.

The Bayesian particle filter also helps to deal with doubling/halving errors by imposing a continuity constraint. A particle filter is a Monte Carlo statistical technique that simulates the evolution of a time-varying system using a large number of samples or particles. The algorithm starts by initializing a number of particles corresponding to the internal state of the system (here, the pitch), which are weighted by the likelihood (the correlation between the spectrum and the harmonic template). The particles are then moved forward in time while adding some noise. The distribution of the noise is controlled by the cross-correlation between neighboring frames; as described by Wang et al., this correlation function indicates whether the pitch is likely to be increasing or decreasing. After the particles are moved they are reweighted, and the process continues to the end of the signal. The distribution of the particles at any point in time is an approximation to the posterior distribution of the pitch.

Options in the [[configuration file|Configuration file]] control the number of particles in the simulation, and the number of independent simulations (or chains) used to produce the estimate. The posterior distribution can be summarized by its mean and standard deviation, and optionally by the maximum a posteriori (or MAP) of the distribution, which is calculated by backtracing through the distribution to find the most likely path. Backtracing can significantly improve the quality and stability of the estimates, though it is extremely intensive computationally [O(N^2)].

## Acknowledgements and References

The time-frequency reassignment code is distributed in a separate package, **libtfr**. Consult its documentation for more information about the algorithm.

The harmonic template algorithm is mostly based on the following two papers:

1. Wang C, Seneff S (2000) Robust pitch tracking for prosodic modeling in telephone speech. IEEE International Conference on Acoustics, Speech, and Signal Processing, 2000. <http://dx.doi.org/10.1109/ICASSP.2000.861827>

2. Shapiro AD, Wang C (2009) A versatile pitch tracking algorithm: From human speech to killer whale vocalizations. J Acoust Soc Am 126: 451–459. <http://dx.doi.org/10.1121/1.3132525>

The particle filter code is based on SMCTC:

Johansen A (2009) SMCTC: Sequential Monte Carlo in C++. J Stat Soft 30:1--41

The Vitterbi algorithm for backtracing the best path through the posterior density:

Godsill S, Doucet A, West MJ (2001) Maximum a posteriori sequence estimation using monte carlo particle filters. Ann Inst Statist Math 53:82&#x2013;96. <http://dx.doi.org/10.1023/A:1017968404964>

The idea for using masks to aid pitch calculations comes from Luscinia, by Robert Lachlan: <http://luscinia.sourceforge.net/>

Thanks to S. Keen, N. Bailey, M. Cohen, C. Dean, and H. D’Angelo for testing early versions of the software; W. Watetu and G. Manyaas for help in obtaining field recordings. This work was supported financially in part by a National Institutes of Health grant, F32-DC008752.

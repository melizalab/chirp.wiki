All adjustable parameters in **chirp** are set in a configuration file.
The file is a simple text file divided into sections, each section
pertaining to a different program or operation.  An example
configuration file ('chirp.cfg') is provided in the examples directory
(or as a separate zip file for standalone installs).  Each option and
parameter is documented, with some discussion of the effects on the
analysis.  Consult this file for the most up-to-date description of
the parameters and their effects.

### Pitch tracking parameters

-   **freq\_range:** sets the range of frequencies that are **input** to the analysis

-   **pitch\_range:** sets the range of frequencies that are considered as
    possible **outputs** of the analysis.  This range
    should almost always be smaller than **freq\_range**

-   **nfft:** sets the frequency resolution of the spectrogram, and the
    number of pitch hypotheses

-   **shift:** sets the temporal shift between frames

-   **winsize:** sets the spectrotemporal resolution of the spectrogram
    calculation

-   **lobes:** sets the number of harmonic lobes in the template. Set between
    1 to 2 times the number of visible harmonics

-   **lobe\_decay:** adjusts the contribution of higher harmonics to the
    template. Small values can help avoid pitch doubling
    errors, but reduce the contribution of high harmonics

-   **max\_jump:** sets the maximum amount the pitch can change between
    frames. This is a hard upper limit.

-   **remask\_likelihood:** determines whether the mask is only used on the
    spectrogram (False) or also on the likelihood (True); that is, if
    after the spectrogram is correlated with the template, if the
    mask is used to rule out pitch values outside the mask.  This can
    greatly increase stability in many cases, but at the cost of
    increased sensitivity to the mask shape.  Bad masks are much more
    likely to result in bad traces

-   **particles:** sets the number of particles used to simulate the
    posterior distribution. Increase to get better
    estimates, at the cost of more computations (especially
    when using the backtrace filter)

-   **chains:** sets the number of independent simulation chains. More
    chains equals better estimates but more computations

-   **pow\_thresh:** sets the minimum power for a frame to be included in
    analysis. If the power is below this threshold at the
    beginning or end of the signal, it will be
    excluded. If it's below in the middle of the signal,
    the tracker will be allowed to drift in those frames

-   **row\_thresh:** similar to pow\_thresh, but sets the minimum proportion
    of frequency bands that must be above zero for a frame
    to be included

-   **rwalk\_scale:** when the tracker is allowed to drift, it adopts a
    random walk with a Gaussian distribution.  This is
    the variance of that Gaussian.

-   **btrace:** sets whether to run the backtrace filter


### Signal comparison parameters

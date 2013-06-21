**Chirp** is a set of tools for analyzing and comparing bioacoustic recordings. You can use it to compare large libraries of recordings from different species or individuals in a population using a variety of algorithms.

**Chirp** includes:

- an algorithm for calculating pitch from harmonic signals, designed for use with noisy field recordings
- algorithms for calculating pairwise similarity, including spectrographic cross-correlation (SP/CC), spectrographic dynamic time warping (SP/DTW), and pitch-based DTW
- a graphical interface for viewing spectrograms and masking out noise
- scripts for batch processing that take advantage of multi-core machines
- a plugin-based architecture that supports new feature extraction and signal comparison algorithms

## Resources

* [[Tutorials]]
* [[Commandline scripts]]
* [[Theory]]
* [[Writing plugins]]
* [[Release notes]]

## Installing

**Chirp** is written in Python. You can install the package as follows: `pip install chirp`.

Or you download a Mac OS X standalone application: LINK HERE. Note that the standalone application does not include the command-line scripts.

Or you download the latest source: `git clone https://github.com/dmeliza/chirp.git`. To install from source, you will need:

1.  Python (>=2.6,<3; <http://www.python.org>)

2.  GEOS (>=3.1; <http://geos.osgeo.org>)

3.  fftw (>= 3.2; <http://www.fftw.org/>)

4.  wxWidgets (VER; LINK)

Most of these programs and libraries are available through package installers.

*compilation instructions*

## License

**chirp** was written by C Daniel Meliza (dan AT meliza.org) and is licensed under the Gnu Public License (GPL) version 2; see COPYING for details.

If you use **chirp** in an academic publication, you are kindly requested to cite the following article: Meliza CD, Keen SC, Rubenstein DR. (2013) Pitch- and spectral-based dynamic time warping methods for comparing field recordings of harmonic avian vocalizations. *Journal of the Acoustical Society of America*. <http://dx.doi.org/10.1121/1.4812269>

THE PROGRAMS ARE PROVIDED "AS IS" WITHOUT WARRANTY OF MERCANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE OR ANY OTHER WARRANTY, EXPRESS OR IMPLIED. IN NO EVENT SHALL THE UNIVERSITY OF CHICAGO OR DR. MELIZA BE LIABLE FOR ANY DIRECT OR CONSEQUENTIAL DAMAGES RESULTING FROM USE OF THE PROGRAMS. THE USER BEARS THE ENTIRE RISK FOR USE OF THE PROGRAMS.




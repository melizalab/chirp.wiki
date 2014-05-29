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
* [[To do]]

## Quick Start

Installing chirp requires some facility with the command line. Do not be discouraged. The simplest solution is to use [anaconda](https://store.continuum.io/cshop/anaconda/) or [miniconda](http://conda.pydata.org/miniconda.html). After you've installed one of these, follow the instructions for your OS.

### OS X and Linux

Open a terminal (on OS X, it's under Applications/Utilities) and run the following commands:

```
conda update conda
conda install -c https://conda.binstar.org/dmeliza chirp
```

On OS X, you should now be able to run chirp by typing `chirp`. On Linux, you will have to type `chirpgui`.

### Windows

Under Windows, open the Anaconda shell (or press the windows start key and enter `cmd` to get a shell).

```
conda update conda
```


### Conda

The simplest method for installing chirp on Linux, OS X, or Windows is to use

### Manual install

Chirp requires the following prerequisites:

1.  Python (>=2.6,&lt;3; <http://www.python.org>)
2.  GEOS (>=3.1; <http://geos.osgeo.org>)
3.  fftw (>= 3.2; <http://www.fftw.org/>)

The following dependencies are optional:

1.  wxPython (2.9.4; <http://www.wxpython.org>) - required for graphical interface
2.  pyaudio (0.2.7; <https://github.com/bastibe/PyAudio>) - required for sound playback


Most of these programs and libraries are available through package installers (see [[OS Notes]]).  Other dependencies will be automatically fetched as part of the installation process.

Due to persistent problems with wxPython and py2app I'm unable to support standalone executable applications for **chirp**, but you can build from source or install a binary Python package. To build from source, get the latest source off github: `git clone https://github.com/melizalab/chirp.git`, or download from one of the links on the [main website](http://melizalab.github.io/chirp).

In the **chirp** source directory, run:

    pip install -r requirements.txt
    pip install -r gui-requirements.txt  # only needed for graphical interface
    python setup.py install

(You may wish to do this in a [virtualenv](http://www.virtualenv.org), but see [[Virtualenv Notes]]).

Binary packages for Windows (XP and 7) are available on [PyPI](https://pypi.python.org/pypi/chirp) - see [[OS Notes]]

## License

**chirp** was written by C Daniel Meliza (dan AT meliza.org) and is licensed under the Gnu Public License (GPL) version 2; see COPYING for details.

If you use **chirp** in an academic publication, you are kindly requested to cite the following article: Meliza CD, Keen SC, Rubenstein DR. (2013) Pitch- and spectral-based dynamic time warping methods for comparing field recordings of harmonic avian vocalizations. *Journal of the Acoustical Society of America*. <http://dx.doi.org/10.1121/1.4812269>

THE PROGRAMS ARE PROVIDED "AS IS" WITHOUT WARRANTY OF MERCANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE OR ANY OTHER WARRANTY, EXPRESS OR IMPLIED. IN NO EVENT SHALL THE UNIVERSITY OF CHICAGO OR DR. MELIZA BE LIABLE FOR ANY DIRECT OR CONSEQUENTIAL DAMAGES RESULTING FROM USE OF THE PROGRAMS. THE USER BEARS THE ENTIRE RISK FOR USE OF THE PROGRAMS.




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

WARNING: the Chirp GUI is not fully functional with the current versions of Windows and wxWidgets. You can still use the commandline programs, but if your goal involves inspecting spectrograms, editing masks, or running jobs in the GUI, you should install Linux in a virtual machine and run chirp there. My apologies, but I'm unable to maintain a version of the software that I'm not using.

Under Windows, you should also install Git [here](http://git-scm.com/download/win), which comes with a basic bash shell. Open the git shell and run the following commands.

```
conda update conda
conda install pip numpy matplotlib wxpython
pip install -i https://pypi.binstar.org/pypi/simple ewave
```

Download the appropriate binary packages for libtfr [here](https://pypi.python.org/pypi/libtfr/) and Shapely [here](https://pypi.python.org/pypi/Shapely#downloads). You will probably want to pick the one for Python 2.7, 64-bit. Run each exe file and make sure it correctly locates your Anaconda installation. Back in the shell, type `conda list` and make sure both libtfr and shapely are present. Now run `easy_install chirp` and you should be able to run the GUI with `chirp` from the command-line.

Some additional installation notes are at [[OS Notes]]

## License

**chirp** was written by C Daniel Meliza (dan AT meliza.org) and is licensed under the Gnu Public License (GPL) version 2; see COPYING for details.

If you use **chirp** in an academic publication, you are kindly requested to cite the following article: Meliza CD, Keen SC, Rubenstein DR. (2013) Pitch- and spectral-based dynamic time warping methods for comparing field recordings of harmonic avian vocalizations. *Journal of the Acoustical Society of America*. <http://dx.doi.org/10.1121/1.4812269>

THE PROGRAMS ARE PROVIDED "AS IS" WITHOUT WARRANTY OF MERCANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE OR ANY OTHER WARRANTY, EXPRESS OR IMPLIED. IN NO EVENT SHALL THE UNIVERSITY OF CHICAGO OR DR. MELIZA BE LIABLE FOR ANY DIRECT OR CONSEQUENTIAL DAMAGES RESULTING FROM USE OF THE PROGRAMS. THE USER BEARS THE ENTIRE RISK FOR USE OF THE PROGRAMS.

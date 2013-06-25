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

## Installing

You will need the following prerequisites installed:

1.  Python (>=2.6,<3; <http://www.python.org>)
2.  GEOS (>=3.1; <http://geos.osgeo.org>)
3.  fftw (>= 3.2; <http://www.fftw.org/>)

To run the graphical interface you will also need:

1.  wxPython (2.8.12; <http://www.wxpython.org>)

Most of these programs and libraries are available through package installers.  Other dependencies will be automatically fetched as part of the installation process.

Due to persistent problems with wxPython I'm unable to support a binary distribution of **chirp**, but building from source is relatively painless. First, get the latest source off github: `git clone https://github.com/dmeliza/chirp.git`.

In the **chirp** source directory, run:

    pip install -r requirements.txt
    pip install -r gui-requirements.txt  # only needed for graphical interface
    python setup.py install

(You may wish to do this in a [virtualenv](http://www.virtualenv.org)).

#### OS X installation

On OS X, wxpython may be somewhat challenging to install. The following steps worked for me on Snow Leopard:

    virtualenv --distribute chirp_env
    source chirp_env/bin/activate
    git clone https://github.com/gldnspud/virtualenv-pythonw-osx.git
    python virtualenv-pythonw-osx/install_pythonw.py chirp_env/
    sudo port install wxWidgets
    sudo port fetch py27-wxpython
    tar jxvf opt/local/var/macports/distfiles/py-wxpython/wxPython-src-2.8.12.1.tar.bz2
    cd wxPython-src-2.8.12.1/wxPython
    python setup.py install


## License

**chirp** was written by C Daniel Meliza (dan AT meliza.org) and is licensed under the Gnu Public License (GPL) version 2; see COPYING for details.

If you use **chirp** in an academic publication, you are kindly requested to cite the following article: Meliza CD, Keen SC, Rubenstein DR. (2013) Pitch- and spectral-based dynamic time warping methods for comparing field recordings of harmonic avian vocalizations. *Journal of the Acoustical Society of America*. <http://dx.doi.org/10.1121/1.4812269>

THE PROGRAMS ARE PROVIDED "AS IS" WITHOUT WARRANTY OF MERCANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE OR ANY OTHER WARRANTY, EXPRESS OR IMPLIED. IN NO EVENT SHALL THE UNIVERSITY OF CHICAGO OR DR. MELIZA BE LIABLE FOR ANY DIRECT OR CONSEQUENTIAL DAMAGES RESULTING FROM USE OF THE PROGRAMS. THE USER BEARS THE ENTIRE RISK FOR USE OF THE PROGRAMS.




## Installing prerequisites

### Snow Leopard (OS X 10.6):

With [MacPorts](http://www.macports.org)

    sudo port install python27 py27-numpy geos fftw-3 py27-wxpython30 py27-setuptools py27-pip
    sudo port install py27-matplotlib -tkinter
    sudo port select --set python python27

### Windows XP

The following steps worked on XP, Service Pack 3:

1. Install Python 2.7.6 (http://www.python.org/getit/)
2. Install the appropriate numpy binary for your version of Windows (see http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy)
6. Install setuptools (https://pypi.python.org/pypi/setuptools)
7. Install libtfr. You may be able to use a binary package at https://pypi.python.org/pypi/libtfr/. Otherwise, try following the directions at https://github.com/melizalab/libtfr/wiki/Windows-Compilation.
8. Install shapely. Use the windows binary installer at https://pypi.python.org/pypi/Shapely#downloads
9. Install wxPython (http://www.wxpython.org/download.php).
10. Install matplotlib (http://matplotlib.org/downloads.html)
11. Install various other dependencies: `easy_install pyparsing python-dateutil pytz`
12. Install chirp! Download the binary egg from [PyPI](https://pypi.python.org/pypi/chirp#downloads) and then run `easy_install chirp-1.2.2-py2.7-win32.egg`

If the installation completed successfully, there will be several executables in `C:\Python27\Scripts`, or wherever you installed Python. You should be able to double-click `chirp.exe` to start the GUI. The commandline scripts will have to be run from a terminal window.

### Windows 7

Install [anaconda](http://continuum.io/downloads). Open the anaconda shell and install dependencies from binstar:

    conda install -c https://conda.binstar.org/public wxpython

Install shapely and libtfr as described above. Download and install chirp from source or binary egg.

## Compilation

### Windows XP

Compilation is tricky on Windows. The following steps worked on XP, Service Pack 3. You should not need to follow these steps if you install a binary.

1. Install MinGW (http://www.mingw.org/)
2. Update your PATH system variable (under Control Panel/System) to include `C:\MinGW\bin` and `C:\Python27\Scripts`, and your PATHEXT variable to include `.py`
3. Create/edit `C:\Python27\Lib\distutils\distutils.cfg` and set
```
[build_ext]
compiler = mingw32
```
4. Build chirp with `python setup.py install`

### Windows 7 / Anaconda

Anaconda comes with MinGW. You'll need to edit `distutils.cfg` (probably under `C:\Anaconda\Lib\distutils`) or `setup.cfg` (in the source directory) as for Windows XP. You will also need to install the `libpython` package in anaconda: `conda install libpython) 
## Installing prerequisites

### Snow Leopard (OS X 10.6):

With [MacPorts](http://www.macports.org)

    sudo port install python27 py27-numpy geos fftw-3 py27-wxpython30 py27-setuptools py27-pip
    sudo port install py27-matplotlib -tkinter
    sudo port select --set python python27

### Windows

Compilation is tricky on Windows. The following steps worked on XP, Service Pack 3; however, the interface is broken in several respects (some keyboard commands don't work).

1. Install Python 2.7.6 (http://www.python.org/getit/)
2. Install the appropriate numpy binary for your version of Windows (see http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy)
3. Install MinGW (http://www.mingw.org/)
4. Update your PATH system variable (under Control Panel/System) to include `C:\MinGW\bin` and `C:\Python27\Scripts`, and your PATHEXT variable to include `.py`
5. Create/edit `C:\Python27\Lib\distutils\distutils.cfg` and set
     [build_ext]
     compiler = mingw32
6. Install setuptools (https://pypi.python.org/pypi/setuptools)
7. Install libtfr. You may be able to use a binary package at https://pypi.python.org/pypi/libtfr/. Otherwise, try following the directions at https://github.com/melizalab/libtfr/wiki/Windows-Compilation (they are similar to these).
8. Install shapely. Use the windows binary installer at https://pypi.python.org/pypi/Shapely#downloads
9. Install wxPython (http://www.wxpython.org/download.php).
10. Install matplotlib (http://matplotlib.org/downloads.html)
11. Install various dependencies: `easy_install pyparsing python-dateutil pytz`
12. Install chirp!

## Installing prerequisites

### Snow Leopard (OS X 10.6):

With [MacPorts](http://www.macports.org)

    sudo port install python27 py27-numpy geos fftw-3 py27-wxpython30 py27-setuptools py27-pip
    sudo port install py27-matplotlib -tkinter
    sudo port select --set python python27
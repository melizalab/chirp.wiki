
On OS X, the following steps may be necessary to get chirp to run in a virtualenv:

    virtualenv --system-site-packages --setuptools env
    source chirp_env/bin/activate
    git clone https://github.com/gldnspud/virtualenv-pythonw-osx.git
    python virtualenv-pythonw-osx/install_pythonw.py env/

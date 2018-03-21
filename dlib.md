
## Setup

```
$ sudo apt-get install build-essential cmake
$ sudo apt-get install libgtk-3-dev
$ sudo apt-get install libboost-all-dev
```

**In your Python virtual env:**
```
$ pip install numpy
$ pip install scipy
$ pip install scikit-image
```

Building dlib from source:

* Clone [dlib](https://github.com/davisking/dlib)
* Modify tools/python/CMakeLists.txt

`set(USE_SSE2_INSTRUCTIONS ON CACHE BOOL "Use SSE2 instructions") `
Already modified in: https://github.com/rahulaga/dlib


```
python setup.py install
```

* Add [locale](https://stackoverflow.com/questions/23941875/setting-utf-8-locale-for-python-in-ubuntu-12-04) correctly (add to your .bashrc)
```
export LC_ALL="en_US.UTF-8"
export LC_CTYPE="en_US.UTF-8"
```
 

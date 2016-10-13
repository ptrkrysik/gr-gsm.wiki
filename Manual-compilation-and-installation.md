If you intend to develop gr-gsm or have problem with pyboms installation - here is description how to manually compile and install gr-gsm from source.

You will need gnuradio, rtl-sdr, gr-osmosdr and libosmocore. For their installation look at homepages of those projects:

* http://gnuradio.org/redmine/projects/gnuradio/wiki
* http://sdr.osmocom.org/trac/wiki/rtl-sdr
* http://sdr.osmocom.org/trac/wiki/GrOsmoSDR
* http://bb.osmocom.org/trac/wiki/libosmocore

Keep in mind that gr-gsm need GNU Radio 3.7.3 and above.

Sometimes it is possible to install these programs/libraries from distibution's repository. 

Distro   | Project  | Packages
---------|----------|----------
KALI 2.0 | [GNURadio](http://gnuradio.org/redmine/projects/gnuradio/wiki) | `apt-get install gnuradio gnuradio-dev`
KALI 2.0 | [rtl-sdr](http://sdr.osmocom.org/trac/wiki/rtl-sdr) | `apt-get install rtl-sdr librtlsdr-dev`
KALI 2.0 | [GrOsmoSDR](http://sdr.osmocom.org/trac/wiki/GrOsmoSDR) |`apt-get install osmo-sdr libosmosdr-dev`
KALI 2.0 | [libosmocore](http://bb.osmocom.org/trac/wiki/libosmocore) | `apt-get install libosmocore libosmocore-dev`

To download gr-gsm sources run following command:

```
git clone https://github.com/ptrkrysik/gr-gsm.git
```

Make sure that you have all required packages (checked on Ubuntu 14.04 and 14.10):

```
sudo apt-get install cmake libboost-all-dev libcppunit-dev swig \
                     doxygen liblog4cpp5-dev python-scipy
```

To compile and install gr-gsm **either** run:

```
cd gr-gsm
mkdir build
cd build
cmake ..
make
sudo make install
```

**or**, if you _don't have and/or **don't want**_ to use **root permissions** then run:

```
cd gr-gsm
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/home/YOUR_HOME_DIR/gr-gsm ../
make
make install

```

and, **if you did follow** the "`CMAKE_INSTALL_PREFIX`" way, then **also setup some environment** VARs:

```
export            PATH=/home/YOUR_HOME_DIR/gr-gsm/bin:$PATH
export      PYTHONPATH=/home/YOUR_HOME_DIR/gr-gsm/lib/python2.7/dist-packages:$PYTHONPATH
export LD_LIBRARY_PATH=/home/YOUR_HOME_DIR/gr-gsm/lib:$LD_LIBRARY_PATH
```
(well, `python2.7` could change depending on your python installation...)

At the end create the `~/.gnuradio/config.conf` config file so gnuradio-companion can find custom blocks of gr-gsm:

```ini
[grc]
local_blocks_path=/usr/local/share/gnuradio/grc/blocks
```

On OS X, to compile from source, you have to make sure you point cmake to the proper python version otherwise swig will crash later one at runtime e.g. (if using gnuradio from macports):

```
cmake -DCMAKE_INSTALL_PREFIX:PATH=/opt/local -DPYTHON_LIBRARY=/opt/local/Library/Frameworks/Python.framework/Versions/2.7/lib/libpython2.7.dylib -DPYTHON_INCLUDE_DIR=/opt/local/Library/Frameworks/Python.framework/Versions/2.7/include/python2.7/ ..
```
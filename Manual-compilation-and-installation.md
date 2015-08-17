If you intend to develop gr-gsm or have problem with pyboms installation - here is description how to manually compile and install gr-gsm from source.

You will need gnuradio, rtl-sdr, gr-osmosdr and libosmocore. For their installation look at homepages of those projects:

* http://gnuradio.org/redmine/projects/gnuradio/wiki
* http://sdr.osmocom.org/trac/wiki/rtl-sdr
* http://sdr.osmocom.org/trac/wiki/GrOsmoSDR
* http://bb.osmocom.org/trac/wiki/libosmocore

Sometimes it is possible to install these programs/libraries from distibution's repository. Keep in mind that gr-gsm need GNU Radio 3.7.3 and above.

To download gr-gsm sources run following command:

```
git clone https://github.com/ptrkrysik/gr-gsm.git
```

Make sure that you have all required packages (checked on Ubuntu 14.04 and 14.10):

```
sudo apt-get install cmake libboost-all-dev libcppunit-dev swig \
                     doxygen liblog4cpp5-dev python-scipy
```

To compile and install gr-gsm run:

```
cd gr-gsm
mkdir build
cmake ..
make
sudo make install
```
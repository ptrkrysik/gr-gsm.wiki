The *gr-gsm* is based on *GNU Radio* signal processing framework and takes advantage of its great features like stream tagging and message passing.
Presence of *GNU Radio* is therefore a basic requirement for compilation and installation of *gr-gsm*. 

The easiest way to install *gr-gsm* it to use *pybombs* installer (GNU Radio install management system). Installation with this tool was tested on Ubuntu 14.04, 14.10 and 15.04 (on 14.10 and 15.04) installation will be much faster as compilation of *GNU Radio* is not necessary).
For installation of pybombs you will need git. On Debian based distributions you can get it with:
```sh
sudo apt-get install git
```
Then download *pybombs* sources using git:
```sh
git clone https://github.com/pybombs/pybombs.git
```

Go into *pybombs* directory and configure it:
```sh
cd pybombs
./pybombs config
```
As an install prefix enter */usr/local/*. On distributions that have *GNU Radio* version 3.7.3 and above in standard repository, *GNU Radio* can be installed from packages without compilation. To avoid this quite lenghty process you can give empty string (space+enter) when asked about 'forcebuild' option. If you miss it you can later change the option by editing the 'forcebuild = ...' line in pybombs/config.dat.
The rest of the options can be left as default.


To check *GNU Radio* version use:
```sh
apt-cache policy gnuradio-dev
```

**Then build and install *gr-gsm* with following command**:
```
sudo ./pybombs install gr-gsm
```

Pybombs will take care of downloading all of required libraries and for installation of *GNU Radio* and building *gr-gsm*.

At the end create the `~/.gnuradio/config.conf` config file so gnuradio-companion can find custom blocks of gr-gsm:

```ini
[grc]
local_blocks_path=/usr/local/share/gnuradio/grc/blocks
```
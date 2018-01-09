Compilation and installation with use of Pybombs
------------------------------------------------

The *gr-gsm* is based on *GNU Radio* signal processing framework and takes advantage of its great features like stream tagging and message passing.
Presence of *GNU Radio* is therefore a basic requirement for compilation and installation of *gr-gsm*. 

The easiest way to install *gr-gsm* it to use *pybombs* installer (GNU Radio install management system). Installation with this tool was tested on Ubuntu 14.04 and 15.10.
For installation of pybombs you will need git. On Debian based distributions you can get it with:
```sh
sudo apt-get install git python-pip
```
Then install *pybombs* with following command:
```sh
sudo pip install PyBOMBS
```

Then configure installation prefix:
```sh
sudo pybombs prefix init /usr/local -a default_prx -R gnuradio-default
sudo pybombs config default_prefix default_prx
```
and download recipes:
```sh
sudo pybombs recipes add gr-recipes git+https://github.com/gnuradio/gr-recipes.git
sudo pybombs recipes add gr-etcetera git+https://github.com/gnuradio/gr-etcetera.git
```

<!-- On distributions that have *GNU Radio* version 3.7.3 and above in standard repository, *GNU Radio* can be installed from packages without compilation. To avoid this quite lengthy process you can give empty string (space+enter) when asked about 'forcebuild' option. If you miss it you can later change the option by editing the 'forcebuild = ...' line in pybombs/config.dat.
The rest of the options can be left as default. 


To check *GNU Radio* version use:
```sh
apt-cache policy gnuradio-dev
```
-->

**Then build and install *gr-gsm* with following command**:
```
sudo pybombs install gr-gsm
```

Pybombs will take care of downloading all of required libraries and for installation of *GNU Radio* and building *gr-gsm*.

It is required to have approximately 3.5GB of free space in /usr/local/src directory as everything will be built in there. If there is no enough space you can configure pybombs to use other directory as installation prefix.

At this moment many operating systems might not know where to look for new libgrgsm library. In order to update cache of links to new libraries run:
```sh
sudo ldconfig
```

<!-- At the end create the `~/.gnuradio/config.conf` config file so gnuradio-companion can find custom blocks of gr-gsm:

```ini
[grc]
local_blocks_path=/usr/local/share/gnuradio/grc/blocks
```
-->

<!--
Installation from packages
--------------------------
Starting from Ubuntu 16.04 it is possible to install gr-gsm from PPA. It is still work in progress, but you can get already working version of gr-gsm this way:

sudo add-apt-repository -y ppa:ptrkrysik/gr-gsm
sudo apt update && sudo apt install gr-gsm

-->
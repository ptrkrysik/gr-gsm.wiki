Installation and building
=========================

This page describes how to build and install the current version of *gr-gsm* (0.43.0 and later), which is ported to **GNU Radio 3.10**. Older instructions, in particular the ones that used PyBOMBS or SWIG, do not apply to it.

Supported systems
-----------------
| System | GNU Radio | Checked automatically (GitHub Actions) |
|---|---|---|
| Ubuntu 24.04 | 3.10.9 | build, unit tests, decoding of a recording, installed programs |
| Ubuntu 26.04 | 3.10.12 | the same |
| Ubuntu 22.04 | 3.10.1 | build, unit tests, installation, uninstallation |
| Debian 12 (bookworm) | 3.10.5 | the same |
| Debian 13 (trixie) | 3.10.12 | the same |

Other distributions that provide GNU Radio 3.10 with its development files should work too, but nobody tests them. **Not supported:** GNU Radio 3.9 and older, and GNU Radio 3.11 / the development version. If your distribution has one of them, build against the system packages of a supported release in a container or a virtual machine, or use the older branch described at the end of this page.

Ubuntu and Debian
-----------------
Install the dependencies:

```sh
sudo apt-get install --no-install-recommends \
    git build-essential cmake pkg-config \
    gnuradio gnuradio-dev gr-osmosdr libosmocore-dev libsndfile1-dev \
    pybind11-dev python3-dev python3-pybind11 python3-packaging
```

Then build, test and install:

```sh
git clone https://github.com/ptrkrysik/gr-gsm.git
cd gr-gsm
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build
sudo cmake --install build
sudo ldconfig
```

`ctest` runs the unit tests (it takes a few seconds, no SDR is needed). Check the result:

```sh
python3 -c "from gnuradio import gsm; print(gsm.receiver)"
grgsm_livemon --help
```

The installation puts these programs into `/usr/local/bin`: `grgsm_decode`, `grgsm_scanner`, `grgsm_capture`, `grgsm_channelize`, `grgsm_livemon` and `grgsm_livemon_headless`. The GNU Radio Companion blocks, the example flowgraphs (`share/gnuradio/examples/gsm`) and the launcher of the live monitor (`share/applications`) are installed too.

Optional: `python3-scipy` is needed only by the experimental receiver blocks (`fcch_detector`, `sch_detector`), `doxygen` builds the API documentation and `python3-docutils` the manual pages. `grgsm_livemon` needs a display, `grgsm_livemon_headless` does not.

Other distributions
-------------------
Install the equivalents of the following, with the header files:

* GNU Radio **3.10** (runtime, blocks, fft, filter and pmt components), with its dependencies such as VOLK,
* gr-osmosdr, which supplies the device drivers (RTL-SDR, HackRF, USRP, bladeRF and others),
* libosmocore, with `libosmocodec`, `libosmocoding` and `libosmogsm`,
* pybind11 and the development files of Python 3 (with the `packaging` module),
* libsndfile (the GNU Radio 3.10.1 CMake files fail without it),
* CMake 3.16 or newer and a C++ compiler.

The build commands are the same as above.

Installing into another prefix
------------------------------
```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$HOME/gr-gsm
cmake --build build --parallel
cmake --install build
```

Then make the programs, the Python module, the shared library and the GNU Radio Companion blocks visible. The exact directory names depend on the distribution, the ones below are what Ubuntu 24.04 uses (look into the installed tree to see yours):

```sh
export PATH=$HOME/gr-gsm/bin:$PATH
export PYTHONPATH=$HOME/gr-gsm/lib/python3.12/dist-packages:$PYTHONPATH
export LD_LIBRARY_PATH=$HOME/gr-gsm/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH
export GRC_BLOCKS_PATH=$HOME/gr-gsm/share/gnuradio/grc/blocks:$GRC_BLOCKS_PATH
```

Uninstalling
------------
Run this in the build directory, from which the program was installed:

```sh
sudo cmake --build build --target uninstall
```

It removes all installed files except the Python bytecode caches (`__pycache__` directories).

An older installation
---------------------
Files left by an older version, a fork or a manual installation make the new one fail in confusing ways: the old GNU Radio Companion block definitions override the new ones (GNU Radio Companion prints "Block with id ... overwritten by"), and an old library may be loaded instead of the new one. Before installing, find them with:

```sh
find /usr/local ~/.local -iname '*gsm*' 2>/dev/null
```

The files of GNU Radio's own GSM speech codec (`vocoder_gsm_*`, `FindGSM.cmake`) are not related to *gr-gsm*, do not remove them, they are installed in `/usr`. If you installed an old version with another prefix, search that prefix.

If you still have the build directory of the old version, run `uninstall` from it as shown above. Otherwise remove the files that the command listed.

The Python module of the SWIG based versions was named `grgsm`. The current one is `gnuradio.gsm`, so `import grgsm` has to be replaced with `from gnuradio import gsm` in your own scripts.

Common problems
---------------
* **`ModuleNotFoundError: No module named 'gnuradio.gsm'`**: the Python module was installed to a prefix that is not in Python's search path. Use the default prefix `/usr/local` or set `PYTHONPATH` as described above.
* **`error while loading shared libraries: libgnuradio-gsm.so`**: run `sudo ldconfig` or set `LD_LIBRARY_PATH`.
* **CMake does not find GNU Radio or reports a missing dependency**: check `gnuradio-config-info --version`, it has to be 3.10.x, and that the `gnuradio-dev` package is installed.
* **`usb_claim_interface error -6`** (RTL-SDR): the device is used by another program, for example another instance of the live monitor or the scanner, or by the kernel DVB driver, see [RTL-SDR setup and calibration](RTL-SDR-setup-and-calibration).
* **GNU Radio Companion does not show the gr-gsm blocks**, or shows messages about overridden blocks: see "An older installation" and `GRC_BLOCKS_PATH`.

PyBOMBS
-------
Earlier versions of this page described installation with PyBOMBS. PyBOMBS is not maintained any more (the last change in its repository is from April 2022) and *gr-gsm* does not support it, so these instructions were removed. Use the packages of your distribution as described above.

Older GNU Radio versions
------------------------
The code for GNU Radio 3.7 and 3.8, which uses SWIG, is kept on the branch [`legacy/swig-gnuradio-3.8`](https://github.com/ptrkrysik/gr-gsm/tree/legacy/swig-gnuradio-3.8). It is not maintained any more.

Reporting a problem
-------------------
If the instructions above do not work, open an issue on [GitHub](https://github.com/ptrkrysik/gr-gsm/issues) and give: the operating system with version, the output of `gnuradio-config-info --version`, how you installed the dependencies, and the **complete** output of the failing command.

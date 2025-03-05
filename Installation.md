Manual compilation and installation
-----------------------------------

In general to install *gr-gsm* installation of folowing dependencies is required:
* *GNU Radio* with header files
* development tools: git, cmake, autoconf, libtool, pkg-config, g++, gcc, make, doxygen, 
* gr-osmosdr
* libosmocore with header files

After installing them download the *gr-gsm*'s source and build it with following commands:
<pre>
git clone https://github.com/ptrkrysik/gr-gsm
cd gr-gsm
mkdir build
cd build
cmake ..
make
</pre>

and as root:
<pre>
make install
ldconfig
</pre>

To speedup compilation instead of "make" you can use parallel build <pre>make -j $nproc</pre> where "$nproc" is number of CPU cores.
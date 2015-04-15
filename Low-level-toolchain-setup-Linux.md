To make things easier for the low-level development, we thought of giving everybody a zipped VirtualBox VM on a USB stick. The VM should be based on Linux and have everything preinstalled, including all tools needed for "Hello World" in C running on the Nucleo board.

I prepared everything including the Hello World code, but in the end I failed becuase it took over one hour to put the 20GB virtual box hard drive onto the USB stick.

Yesterday we tried instead of installing everything "manually", and it worked relatively well for Leith and Amir.
It takes only around 30 minutes to install everything.

So here are the instruction to set up the toolchain manually. You could do that either on your own PC at home or on a AF laptop.

##################

If you only have a Windows OS: - follow e.g. this guide: http://www.psychocats.net/ubuntu/virtualbox
- when you get to the hard disk creation dialog, pick "fixed size" and assign around 20GB instead of default 8GB. (8GB is not really enough for (K)Ubuntu.
- start the VM

From the VM or if you already run Linux: - open a console ("Konsole" in Kubuntu) and install openocd (write "sudo apt-get install openocd")
- install an arm compiler ("sudo apt-get install gcc-arm-none-eabi")
- install the debugger ("sudo apt-get install gdb-arm-none-eabi")
- install git (the same way, sudo apt-get...)
- install openocd
- install cmake
- install vim
- install eclipse (do NOT use apt-get, download from the eclipse website (choose "for C/C++ developers", Linux 64bit) and extract it. no "installation" necessary as eclipse is java)
- install eclipse arm plugin http://gnuarmeclipse.livius.net/blog/plugins-install/

ST cube drivers: - download and extract STM32cubeF4 http://www.st.com/web/en/catalog/tools/PF259243#


---------------------------------------


=================================
toolchain setup for stm32/nucleo
=================================


openocd setup
==============

We need to use openocd-0.9 because the 0.8 version does not support the nucleo board yet.
To download, compile and install do the following:

- make a openocd directory, cd to it
- do git clone git://git.code.sf.net/p/openocd/code openocd-code
- install libtool (sudo apt-get install libtool)
- install autotools (sudo apt-get install autoconf)
- install libusb (sudo apt-get install libusb-1.0-0-dev)
- run ./configure --verbose --enable-maintainer-mode --enable-stlink
- run make
- run sudo make install

- test connection to the board: sudo openocd -f /usr/local/share/openocd/scripts/board/st_nucleo_f4.cfg

openocd programming
==========================

sudo openocd -f /usr/local/share/openocd/scripts/board/st_nucleo_f4.cfg -c "program <compiled elf file> verify reset exit"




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
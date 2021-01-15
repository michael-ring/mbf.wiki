To be able to use MBF with all boards supported there are some steps necessary to prepare your computer.

When you are new to programming embedded controllers with FreePascal then best follow this guide by the word, there are some bits and pieces that need to be in place so that you can have an easy start.

## First Step: Use fpcupdeluxe to create a working environment on your computer:

Download latest fpcupdeluxe here:

[Download latest fpcupdeluxe release](https://github.com/LongDirtyAnimAlf/fpcupdeluxe/releases)

Select the current stable fpc version and stable Lazarus or, if you prefer, trunk version of Lazarus.

Then select C:\fpcupdeluxe or $HOME/fpcupdeluxe as the installation target and hit the button to build both fpc and lazarus.

For now, do not install anything else, especially do not install the embedded support as this part is currently limited to support for armv6m targets.

More information on fpcupdeluxe can be found here:

[FpcUpDeluxe Wiki](https://wiki.lazarus.freepascal.org/fpcupdeluxe)

## Second Step: Clone MBF Framework from github to a directory of your choice:

[Home of mbf on GitHub](https://github.com/michael-ring/mbf)

## Third Step: Download Compiler and Debugger Pack for you fpcupdeluxe installation

Todo: MacOSX Binutils+GDB Pack
Todo: MacOSX FPC Pack
Todo: Windows Binutils+GDB Pack
Todo: Windows FPC Pack
Todo: Linux Binutils+GDB Pack
Todo: Linux FPC Pack

There are also patches available so that you can patch and build a compiler on your own, but the easiest way is to just download the packs and to install them inside of your fpcupdeluxe installation






<h1>GCC</h1>

GCC stands for “GNU Compiler Collection”. GCC is an integrated distribution of compilers for several major programming languages. These languages currently include C, C++, Objective-C, Objective-C++, Fortran, Ada, D, and Go. 

How to download :
* Install [Visual Studio Code](https://code.visualstudio.com/download).
* Install the [C/C++ extension for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools). You can install the C/C++ extension by searching for 'c++' in the Extensions view
* Get the latest version of Mingw-w64 via [MSYS2](https://www.msys2.org/), which provides up-to-date native builds of GCC, Mingw-w64, and other helpful C++ tools and libraries. You can download the latest installer from the MSYS2 page
* Follow the Installation instructions on the [MSYS2 website](https://www.msys2.org/) to install Mingw-w64. Take care to run each required Start menu and pacman command, especially Step 7, when you will install the actual Mingw-w64 toolset (pacman -S --needed base-devel mingw-w64-x86_64-toolchain).
* Add the path to your Mingw-w64 bin folder to the Windows PATH environment variable by using the following steps:
  1. In the Windows search bar, type 'settings' to open your Windows Settings.
  2. Search for Edit environment variables for your account.
  1. Choose the Path variable in your User variables and then select Edit.
  1. Select New and add the Mingw-w64 destination folder path to the system path. The exact path depends on which version of Mingw-w64 you have installed         and where you installed it. If you used the settings above to install Mingw-w64, then add this to the path: C:\msys64\mingw64\bin.
  1. Select OK to save the updated PATH. You will need to reopen any console windows for the new PATH location to be available

<h1>GDB</h1>

Gdb is a debugger for C (and C++). It allows you to do things like run the program up to a certain point then stop and print out the values of certain variables at that point, or step through the program one line at a time and print out the values of each variable after executing each line.

* gcc -g myprogram.c
Compiles myprogram.c with the debugging option (-g). You still get an a.out, but it contains debugging information that lets you use variables and function names inside GDB, rather than raw memory locations
* gdb a.out
Opens GDB with file a.out, but does not run the program. You’ll see a prompt (gdb)

<h1>Source :</h1>

- https://code.visualstudio.com/docs/cpp/config-mingw
- https://betterexplained.com/articles/debugging-with-gdb/
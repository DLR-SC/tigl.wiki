## Getting the prerequisites

TiGL depends on following software/libraries to build properly:
  1. CMake (http://www.cmake.org/)
  2. OpenCascade or OCE.
   - **Windows**: Download the latest OCE binaries from https://github.com/tpaviot/oce/releases.
   - **Linux**: Download our pre-compiled OCE packages from the Open Build Service
      - For rpm based distros (OpenSuse, RedHat...) <https://software.opensuse.org/download.html?project=home%3Amartinsiggel&package=OCE-devel>
      - For deb based distros (Debian, Ubuntu, Mint...) <https://software.opensuse.org/download.html?project=home%3Amartinsiggel&package=liboce-dev>
   - **Mac**: Build OCE from sources (see https://github.com/tpaviot/oce/wiki/Build-(Mac-OSX))
  3. TiXI (http://tixi.googlecode.com)
  4. For TiGL Viewer (optional): Qt 4 (http://qt-project.org/)


## Windows

We recommend building TiGL with Visual C++ 2010 as a 32bit variant. The free Visual C++ Express also works. Other compilers should do as well, but we don't porivide any support for them.

### Getting the prerequisites
 - Download the CMake installer from http://www.cmake.org/ and install it.
 - Download OCE binaries for VS2010 from https://github.com/tpaviot/oce/releases and extract them.
 - Download and extract latest TiXI binaries from https://code.google.com/p/tixi/wiki/Downloads?tm=2
 - Optional: Download and install Qt 4.8 for VS2010 from http://download.qt.io/archive/qt/4.8/

### Build steps:
 1. Extract the TiGL Code to a directory of your choice. In this tutorial, the directory will be d:\src\tigl
 2. Open the command shell (Press Windows key and type in cmd.exe)
 3. Change into the TiGL source directory, e.g.

   ```
   cd d:\src\tigl
   ```
 4. Create a build directory and change into it

   ```
   mkdir build && cd build
   ```
 5. Create the building environment by running cmake

   ```
   cmake -G "Visual Studio 10 2010" -DTIXI_PATH=d:\src\tixi-binaries -DCASROOT=d:\src\oce-binaries -DCMAKE_INSTALL_PREFIX=install ..
   ```
   You might change the paths where you extracted TiXI and OCE.

 6. If everything is fine, close the command shell. Open the Windows Explorer and go to the ```d:\src\tigl\build```
    directory. Open the TIGL.sln file with Visual C++.

 7. In Visual C++, perform the *Release* build of the ALL_BUILD project. The Debug build would require a special OCE debug version.

 8. Finally install TiGL by building the INSTALL project. You can find the installed TiGL in ```d:\src\tigl\build\install```

## Ubuntu / Mint / Debian Linux

### Getting the prerequisites
 1. Please add our package repository matching your distribution via

   ```sh
   echo 'deb http://download.opensuse.org/repositories/home:martinsiggel/xUbuntu_13.04/ /' >> /etc/apt/sources.list.d/tigl.list 
   sudo apt-get update
   ```

   Replace the string xUbuntu_13.04 by your distribution id. This allows installing opencascade 
   and tixi from out repository.

 2. Install the dependencies via

   ```sh
   sudo apt-get install cmake libtixi-dev qt4-dev-tools liboce-dev
   ```

### Build steps:

 1. Download and extract the tigl source. For this tutorial, TiGL is extracted to $HOME/src/tigl
 2. Open a command shell, enter into the TiGL directory and create a build directory by:
  
   ```sh
   cd $HOME/src/tigl
   mkdir build
   ```

 3. Create the makefiles by running cmake:

   ```sh
   cmake -DCMAKE_INSTALL_PREFIX=install ..
   ```
   You might change the installation directory.

 4. If no errors occured, build TiGL:

   ```sh
   make
   ```

 5. (Optional) install TiGL:
   ```sh
   (sudo) make install
   ```
   sudo is only required, if you want to install it into a system path like ```/usr/local```

## Mac OS X

Download the CMake installer from http://www.cmake.org/ and install it.

Build OCE as described [here](https://github.com/tpaviot/oce/wiki/Build-%28Mac-OSX%29)

Download and install QT 4.8 or newer. Tixi has to be build from source (see https://code.google.com/p/tixi/wiki/InstallationHowto)


## Python interface

If python is installed, the python interface will be automatically built at the compile phase. The resulting file `tiglwrapper.py` is located under `buildDir/lib/`. When using the TiGL installer, the python wrapper can be found in `installDir/share/tigl/python/`. To install the TiGL python wrapper, please copy this file in your `python/Lib/site-packages/` folder.

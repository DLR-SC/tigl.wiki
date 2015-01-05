# Building the TiGLViewer Android App with Linux

# Introduction

In this page we want to give a step by step tutorial, how to build the TiGLViewer Android App from Linux. You can also build the App from Windows with slightly modified instructions.

Before you start development, you need to:
 1. Download the Java JDK from http://www.oracle.com/technetwork/java/javase/downloads . Please download the binary 'tar.gz' version instead of an rpm.
 1. Download the Android SDK from http://developer.android.com/sdk . It's best to download the complete ADT bundle since it already includes an android target platform, an emulator and much more...
 1. Download the Android NDK from http://developer.android.com/tools/sdk/ndk
 1. Install **`git`** and **`cmake`** with your linux package manager
 1. The build of the TiGLViewer App requires a number of third party libraries to compile, like OpenSceneGraph, OpenCASCADE and others. Fortunately, you don't have to compile these for yourself as we provide prebuild ARM and x86 binaries for android. Please download them from http://sourceforge.net/projects/tigl/files/DevTools/3rdparty-android.tar.gz/download .

![](https://github.com/rainman110/tigl/wiki/images/TiGLViewerApp.jpg)

# Details

From now on, we assume, that each downloaded file is located under ~/Downloads/. All commands will be executed from a shell terminal.

 - Open a shell and create a development directory "Devel" and go into the directory.

 ```bash
 mkdir ~/Devel
 cd ~/Devel
 ```
 - Extract the Java JDK, the Android SDK and NDK. Please note, that the downloaded files might be named differently.

 ```bash
 tar -zxvf ~/Downloads/jdk-7u45-linux-i586.tar.gz
 unzip ~/Downloads/adt-bundle-linux-x86-20131030.zip
 tar -jxvf ~/Downloads/android-ndk-r9c-linux-x86.tar.bz2
 ```
 - Set the JAVA_HOME, the ANDROID_SDK_HOME and ANDROID_NDK_HOME environment variables

 ```bash
 export JAVA_HOME=~/Devel/jdk1.7.0_45/
 export ANDROID_SDK_HOME=~/Devel/adt-bundle-linux-x86-20131030/sdk/
 export ANDROID_NDK_HOME=~/Devel/android-ndk-r9c/
 ```


 - Install the android support library and repository. Type:

 ```bash
 $ANDROID_SDK_HOME/tools/android
 ```
 and select both packages from the *Extras* repository as below
    ![](http://developer.android.com/images/tools/sdk-manager-support-libs.png)


 - Extract the 3rd party precompiled libraries

 ```bash
 tar -zxvf ~/Downloads/3rdparty-android.tar.gz
 ```
 - Download the TiXI xml library into the 3rdparty folder

 ```bash
 cd 3rdparty-android
 git clone https://code.google.com/p/tixi/
 ```
 - Prepare tixi for android build by typing in
 
 ```bash
 echo  \
 "#ifndef TIXI_VERSION_H
 #define TIXI_VERSION_H
 #define TIXI_VERSION_STRING      \"2.1.0\"
 #endif" \
 > tixi/src/tixi_version.h
 ```
 - Set your NDK_MODULE_PATH environment variable so that the build process finds your 3rdparty libraries:

 ```bash
 export NDK_MODULE_PATH=~/Devel/3rdparty-android
 ```
 - Get the tigl android code with git

 ```bash
 cd ~/Devel
 git clone -b android https://code.google.com/p/tigl
 cd tigl
 ```
 - Configure tigl with cmake
 
 ```bash
 cmake -DTIGL_ANDROID=ON .
 ```
 - If no errors occured during the cmake configuration step, you can do the build by typing

 ```bash
 make
 ```
  If you get an error like *failed to find target android-15*, please check, which android platform your Android SDK supports by entering

 ```bash
 $ANDROID_SDK_HOME/tools/android list targets
 ```
  and change the file TiGLViewerAndroid/build.gradle to your SDK target. Another 'make' will do the rest.
 - The resulting apk file can be found under TiGLViewerAndroid/build/apk
**Happy coding!**
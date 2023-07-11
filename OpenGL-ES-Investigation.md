This page captures information on how to directly support OpenGL ES and EGL in Coin3D. This is a Work-In-Progress; it is derived from the work begun by [epuzanov](https://github.com/epuzanov/coin/tree/glue_egl). The POC is targeting the Ubuntu 22.04 LTS 64-bit platform.

## Table of Contents
* [Resources](#resources)
* [EGL Branch](#egl-branch)
  * [Dependencies](#dependencies)
  * [Details](#details)
    * [Download the Source](#download-the-source)
    * [Run CMake](#run-cmake)
    * [Build Coin for EGL](#build-coin-for-egl)
    * [Install Coin for EGL](#install-coin-for-egl)
* [Test EGL Build](#test-egl-build)
  * [Build SoQt Widget Toolkit](#build-soqt-widget-toolkit)
  * [Build Quarter Widget Toolkit](#build-quarter-widget-toolkit)
  * [Build HelloCone Example](#build-hellocone-example)
    * [SoQt GUI](#soqt-gui)
      * [Using XCB](#using-xcb-with-soqt)
      * [Using Wayland](#using-wayland-with-soqt)
    * [Quarter GUI](#quarter-gui)
      * [Using XCB](#using-xcb-with-quarter)
      * [Using Wayland](#using-wayland-with-quarter)

# Resources

* [Initial Investigation](https://github.com/epuzanov/coin/tree/glue_egl)

# EGL Branch

The branch, **glue_egl**, provides modifications to the coin **master** branch to enable EGL support.

# Build Instructions

This section describes how to build coin with EGL support.

## Dependencies

The following dependencies have been identified:

* Ubuntu 22.04 LTS 64-bit platform
* The following packages were installed:
````
sudo apt-get install git build-essential libwayland-dev glmark2-wayland mesa-utils libgles2-mesa-dev
sudo apt-get install g++ mesa-common-dev libglu1-mesa-dev freeglut3-dev autoconf autogen doxygen cmake
sudo apt-get install libboost-dev libboost-all-dev
````
 * Qt v5.15.2

## Details

To build the EGL-enabled software, use the **COIN_BUILD_EGL** option to force an EGL build.

### Download the Source

To retrieve the source, do the following:

````
git clone --recurse-submodules --branch glue_egl https://github.com/magic-lantern-studio/coin coin
````

The source tree will be cloned into the _coin_ directory. Also, the branch will be set to _glue_egl_, bringing in all the modifications made to support EGL.

### Run CMake

Use cmake to generate the Unix Makefiles with the following command:

````
cmake -Hcoin -Bcoin_egl_build -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=Release -DCOIN_BUILD_DOCUMENTATION=OFF -DCOIN_BUILD_EGL=ON
````
This will create a **coin_egl_build** directory containing the build Makefile hierarchy.

> :information_source: Note: To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**

### Build Coin for EGL

Compile the source using the cmake generated environment:

````
cd coin_egl_build
make
````

### Install Coin for EGL

Install the Coin libraries:

````
cd coin_egl_build
sudo make install
````

# Test EGL Build

To test the EGL build, use the [SoQt GUI Widget Toolkit](https://github.com/magic-lantern-studio/soqt/wiki) and [mle-soqt-examples](https://github.com/magic-lantern-studio/mle-soqt-examples) from Wizzerworks.

## Build SoQt Widget Toolkit

Use the **master** branch in [SoQt GUI Widget Toolkit](https://github.com/magic-lantern-studio/soqt/wiki), building and linking against the Coin EGL build. No additional configuration is required.

## Build Quarter Widget Toolkit

Use the **master** branch in [Quarter GUI Widget Toolkit](https://github.com/magic-lantern-studio/quarter/wiki), building and linking against the Coin EGL build. No additional configuration is required.

## Build HelloCone Example

### SoQt GUI

EGL support for the SoQt GUI only works with the XCB platform.

#### Using XCB with SoQt

Use the **master** branch in the [mle-soqt-examples](https://github.com/magic-lantern-studio/mle-soqt-examples), building against the Coin EGL build and the SoQt libraries. To execute the _HelloCone_ application without errors, set the following runtime environment variables:

* COIN_GL_NO_CURRENT_CONTEXT_CHECK=1
* QT_QPA_PLATFORM=xcb
* LD_LIBRARY_PATH==<your_path_to_QT5.15.2_lib>:/usr/local/lib.

where "<your_path_to_QT5.15.2_lib>" is the path to where the Qt v5.15.2 libraries were installed (e.g. /home/msm/bin/Qt/5.15.2/gcc_64/lib).

> :information_source: Note: COIN_GL_NO_CURRENT_CONTEXT_CHECK is used to workaround an issue where the EGL context is not initialized, prior to eglglue_init() being called. This is also a problem with AGL support.

#### Using Wayland with SoQt

:warning: Setting _**QT_QPA_PLATFORM=wayland**_ does not work for a Wayland platform when using SoQt.

### Quarter GUI

EGL support for the Quarter GUI works with the XCB platform. Wayland support is a work-in-progress. 

#### Using XCB with Quarter

Use the **master** branch in the [mle-quarter-examples](https://github.com/magic-lantern-studio/mle-quarter-examples), building against the Coin EGL build and the Quarter libraries. To execute the _HelloCone_ application without errors, set the following runtime environment variables:

* COIN_GL_NO_CURRENT_CONTEXT_CHECK=1
* QT_QPA_PLATFORM=xcb
* LD_LIBRARY_PATH==<your_path_to_QT5.15.2_lib>:/usr/local/lib.

where "<your_path_to_QT5.15.2_lib>" is the path to where the Qt v5.15.2 libraries were installed (e.g. /home/msm/bin/Qt/5.15.2/gcc_64/lib).

> :information_source: Note: COIN_GL_NO_CURRENT_CONTEXT_CHECK is used to workaround an issue where the EGL context is not initialized, prior to eglglue_init() being called. This is also a problem with AGL support.

#### Using Wayland with Quarter

Setting _**QT_QPA_PLATFORM=wayland**_ is partially working, but not for prime-time usage.

> :information_source: Quarter on Qt v5.15.x has been ported to use the _QOpenGLWidget_ widget in order to support Wayland.
> Use the **qopenglwidget-port** branch in [Quarter GUI Widget Toolkit](https://github.com/magic-lantern-studio/quarter/wiki), building and linking against the Coin EGL build.
> Currently Quarter is using _OpenGLWidget_ as the default for Qt6.x.
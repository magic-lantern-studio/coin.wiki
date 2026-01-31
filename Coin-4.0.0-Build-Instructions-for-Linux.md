This page describes how to build Coin v4.0.0 for the Ubuntu 22.04 LTS platform. These instructions use the new CMake build environment (autoconf support has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

## Table of Contents
* [Build Dependencies](#build-dependencies)
  * [Install Boost Libraries](#install-boost-libraries)
* [Download the Source](#download-the-source)
* [Run CMake](#run-cmake)
* [Build Coin](#build-coin)
* [Install Coin](#install-coin)
* [Build CMake Package](#build-cmake-package)

# Build Dependencies

Install the required tools and development libraries:

````
sudo apt-get install git g++ mesa-common-dev libglu1-mesa-dev freeglut3-dev autoconf autogen doxygen cmake
````

## Install Boost Libraries (Obsolete)

>[!Note]
> Boost is no longer required to build Coin v4.0.7). So go ahead and skip this step.

Install the dependent Boost libraries:

````
sudo apt install libboost-dev
sudo apt install libboost-all-dev
````

To validate that Boost has been installed correctly, run:

````
dpkg -s libboost-dev | grep Version
````

# Download the Source

The Coin 4.0.0 source code resides on Github (https://github.com/magic-lantern-studio/coin). It is in a Git repository and the following command can be used to retrieve the source:

````
git clone --recurse-submodules --branch magiclantern https://github.com/magic-lantern-studio/coin coin
````

The source tree will be cloned into the _coin_ directory. Also, the branch will be set to _magiclantern_, bringing in all the modifications made to support the Magic Lantern projects.

# Run CMake

Use _cmake_ to generate a build environment with UNIX Makefiles.

````
cmake -Hcoin -Bcoin_build -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=Release -DCOIN_BUILD_DOCUMENTATION=OFF
````

This will create a **coin_build** directory containing the build Makefile hierarchy.

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**

# Build Coin

Build the Coin library, **libCoin.so**:

````
cd coin_build
make
````

# Install Coin

To install the library, header files and documentation, do the following:

````
make install
````

The library will be installed in _/usr/local/lib/libCoin.so_. The header files will be installed in the _/usr/local/include_ directory. HTML pages are populated in the _/usr/local/share/doc/coin/html_ directory. The manual pages are installed into _/usr/local/man_.

# Build CMake Package

CPack is a tool within CMake that generates installers and packages for software projects.

cpack.d is not created by default. To create a build environment with cpack.d, add **-DCOIN_USE_CPACK=ON** to the CMake generation command above. For example:

`````
cmake -Hcoin -Bcoin_build -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=Release -DCOIN_BUILD_DOCUMENTATION=OFF -DCOIN_USE_CPACK=ON
`````

## Create Package

To create a package description for CMake, do the following:

`````
cd coin_build/cpack.d
cpack --config debian.cmake
cpack --config fedora.cmake
`````

>[!Note]
> Debian is the preferred Linux distribution for Magic Lantern since all the example host platforms are based on Ubuntu 22.04 LTS.
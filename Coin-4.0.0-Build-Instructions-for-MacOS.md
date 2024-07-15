This page describes how to build Coin v4.0.0 for the Macintosh OS platform. These instructions use the new CMake build environment (autoconf support has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

## Table of Contents
* [Build Dependencies](#build-dependencies)
  * [Install Boost Libraries](#install-boost-libraries)
* [Download the Source](#download-the-source)
* [Run CMake](#run-cmake)
* [Build Coin](#build-coin)
* [Install Coin](#install-coin)

# Build Dependencies

Install the required tools and development libraries:

* Git
* Xcode
* CMake
* brew
* Doxygen

## Install Boost Libraries

Install the dependent Boost libraries:

````
brew install boost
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

> [!Note]
> If you are using a Boost version > 1.82 you may need to specify the C++ Standard version on the CMake command line,
> e.g. -DCMAKE_CXX_STANDARD=11.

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

The library will be installed in _/usr/local/lib/libCoin.dylib_. The header files will be installed in the _/usr/local/include_ directory. HTML pages are populated in the _/usr/local/share/doc/coin/html_ directory. The manual pages are installed into _/usr/local/man_.
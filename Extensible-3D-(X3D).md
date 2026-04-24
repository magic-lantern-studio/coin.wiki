This page provides information on the Coin support for X3D.

## Table of Contents

* [X3D Overview](#x3d-overview)
* [X3D Standards](#x3d-standards)
* [Coin Implementation](#coin-implementation)
* [Build Instructions](#build-instructions)
  * [Download the Source](#download-the-source)
  * [Linux Build Instructions](#linux-build-instructions)
    * [Create and Build Source](#create-and-build-source)
  * [Windows 11 Build Instructions](#windows-11-build-instructions)
    * [Dependencies](#dependencies)
    * [Create and Build Source](#create-and-build-source-1)
* [Resources](#resources)

# X3D Overview

The X3D standard is an extensible framework and ecosystem for describing, composing, simulating, and collaboratively navigating and constructing 3D scenes. It originated from VRML and is extensible, interoperable, and runs on all platforms including desktops, tablets, and phones.

* X3D is a file format and run-time architecture to represent and communicate 3D scenes and objects.
* X3D fully represents three-dimensional (3D) data.
* X3D is developed and maintained by the Web3D Consortium and ratified by the International Standards Organization (ISO). 
* X3D has evolved from the original Virtual Reality Modeling Language (VRML), still viable since 1997, into the considerably more mature and refined [ISO X3D standard](http://www.web3d.org/standards).
* X3D provides a system for the storage, retrieval and playback of real-time 3D scenes in multiple applications, all within an open architecture that supports a wide array of domains and user scenarios.

More information can be found on the Web3D web site, [What is X3D?](https://www.web3d.org/x3d/what-x3d).

# X3D Standards

The following X3D standards are relevant to the Coin library and tools.

## V3.0 - ISO/IEC 19775:2004

The initial release of the X3D Coin implementation will be for V3.0 of the specification. This will be a base on which more current versions of the specification may be constructed.

* https://www.web3d.org/standards/version/V3.0
* 9775-1, ISO/IEC 19775:2004, V3.0, **X3D Abstract : Node Definitions**, IS 2005-11-10, [HTML](https://www.web3d.org/documents/specifications/19775-1/V3.0/index.html)

# Coin Implementation

The [X3D branch](https://github.com/magic-lantern-studio/coin/tree/X3D) in the Coin repository is an implementation of the X3D standard. It is currently a work-in-progress and has not yet been released for general consumption. Use at your own risk.

# Build Instructions

## Download the Source

The Coin 4.0.0 source code resides on Github (https://github.com/magic-lantern-studio/coin). It is in a Git repository and the following command can be used to retrieve the source:

`````
git clone --recurse-submodules --branch X3D https://github.com/magic-lantern-studio/coin coin
`````

The source tree will be cloned into the _coin_ directory. Also, the branch will be set to _X3D_, bringing in all the modifications made to support Extensible 3D projects.

## Linux Build Instructions

Use these instructions to build X3D for the Ubuntu 24.04 LTS 64-bit platform.

### Create and Build Source

To build support for X3D, use the following commands:

`````
cmake -Hcoin -Bcoin_x3d_release_build -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=Release -DCOIN_BUILD_DOCUMENTATION=OFF -DHAVE_X3D=ON -DHAVE_VRML97=OFF
`````
This will create the _coin_x3d_release_build_ build directory for X3D.

Now build the the source using:

`````
cd coin_x3d_release_build
make
make install
`````
## Windows 11 Build Instructions

Use these instructions to build using **Visual Studio 17 2022** Makefiles.

### Dependencies

Windows platforms require the SuperGLU library for NURBS rendering. Instructions for building SuperGLU can be found at [Visual Studio SuperGLU Build](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Windows#visual-studio-superglu-build)

### Create and Build Source

To build support for X3D, use the following commands:

`````
cmake -Hcoin -Bcoin_x3d_release_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DCMAKE_BUILD_TYPE=Release -DCOIN_BUILD_DOCUMENTATION=OFF -DUSE_SUPERGLU=ON -DHAVE_X3D=ON -DHAVE_VRML97=OFF
`````
This will create the _coin_x3d_release_build_ build directory for X3D.

Now build the the source using:

`````
cmake --build coin_x3d_release_build --target ALL_BUILD --config Release -- /nologo /verbosity:minimal /maxcpucount
`````

# Resources

* Web3D Organization: https://www.web3d.org/
* X3D Specifications - ISO/IEC-19775-1: https://www.web3d.org/standards/number/19775-1
* Testing and Examples: https://www.web3d.org/x3d/content/examples/Basic/#X3dSpecifications
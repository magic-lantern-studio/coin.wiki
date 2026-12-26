This page provides information on the Coin support for X3D.

## Table of Contents

* [X3D Overview](#x3d-overview)
* [X3D Standards](#x3d-standards)
* [Coin Implementation](#coin-implementation)
  * [Branches](#branches)
  * [Testing](#testing)
* [Build Instructions](#build-instructions)
  * [Download the Source](#download-the-source)
  * [Build Options](#build-options)
  * [Scripting with QuickJS-ng](#scripting-with-quickjs-ng)
  * [Rigid Body Physics with ODE](#rigid-body-physics-with-ode)
  * [Distributed Simulation](#distributed-simulation)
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

## V3.3 - ISO/IEC 19775:2013

The first release of the X3D Coin implementation will target the Immersive profile of V3.3 of the specification. Support for the rest of the Full profile will follow.

* https://www.web3d.org/standards/version/V3.3
* ISO/IEC 19775-1:2013, V3.3, **X3D Architecture and Base Components**, [HTML](https://www.web3d.org/documents/specifications/19775-1/V3.3/index.html)
* ISO/IEC 19775-2:2015, V3.3, **X3D Scene Access Interface (SAI)**, [HTML](https://www.web3d.org/documents/specifications/19775-2/V3.3/index.html)
* ISO/IEC 19776-1:2015, V3.3, **X3D Encodings: XML**, [HTML](https://www.web3d.org/documents/specifications/19776-1/V3.3/index.html)
* ISO/IEC 19776-2:2015, V3.3, **X3D Encodings: Classic VRML**, [HTML](https://www.web3d.org/documents/specifications/19776-2/V3.3/index.html)
* ISO/IEC 19776-3:2015, V3.3, **X3D Encodings: Compressed Binary**, [HTML](https://www.web3d.org/documents/specifications/19776-3/V3.3/index.html)
* ISO/IEC 19777-1, V3.3, **X3D Language Bindings: ECMAScript**, [HTML](https://www.web3d.org/documents/specifications/19777-1/V3.3/index.html)

## V3.0 - ISO/IEC 19775:2004

The earlier _X3D_ branch is based on V3.0 of the specification.

* https://www.web3d.org/standards/version/V3.0
* ISO/IEC 19775-1:2004, V3.0, **X3D Abstract : Node Definitions**, IS 2005-11-10, [HTML](https://www.web3d.org/documents/specifications/19775-1/V3.0/index.html)

# Coin Implementation

X3D support is a work-in-progress and has not yet been released for general consumption. Use at your own risk.

## Branches

* [X3D-v3.3](https://github.com/magic-lantern-studio/coin/tree/X3D-v3.3) is the current development branch. It is implementing V3.3 of the specification on top of the latest Coin _master_ branch. The first release target is the Immersive profile.
* [X3D](https://github.com/magic-lantern-studio/coin/tree/X3D) is the earlier implementation, based on V3.0 of the specification.

>[!Note]
> The build instructions on this page are for the **X3D-v3.3** branch. Phases 0 to 7 and the conformance run of Phase 8 are done, with all 233 nodes of X3D 3.3: the 132 nodes needed for the Interchange, Interactive, Immersive, CADInterchange and MedInterchange profiles, the other 101 nodes of the Full profile, including cube maps, followers, pick sensors, layers, layouts, geospatial nodes, NURBS, humanoid animation, particles, rigid body physics and distributed simulation, GLSL shaders, volume rendering, prototypes, the Scene Access Interface (SAI) for C++, and ECMAScript in _Script_ nodes. X3D files can be read and written in the XML (_.x3d_), Classic VRML (_.x3dv_) and compressed binary (_.x3db_) encodings, and Inventor and VRML97 scenes can be converted to X3D. For movies, the application has to supply a video decoder. Java, and encrypted or signed binary files, are not supported yet.

## Testing

See [[X3D Version 3.3 Testing]] for how to run the X3D tests, and for the current results.

# Build Instructions

## Download the Source

The Coin 4.0.0 source code resides on Github (https://github.com/magic-lantern-studio/coin). It is in a Git repository and the following command can be used to retrieve the source:

`````
git clone --recurse-submodules --branch X3D-v3.3 https://github.com/magic-lantern-studio/coin coin
`````

The source tree will be cloned into the _coin_ directory. Also, the branch will be set to _X3D-v3.3_, bringing in all the modifications made to support Extensible 3D projects.

## Build Options

| Option | Default | Description |
|---|---|---|
| **HAVE_X3D** | OFF | Set to ON to include X3D support. |
| **HAVE_X3D_SCRIPTING** | OFF | Set to ON to run ECMAScript in X3D scenes. Needs **HAVE_X3D** and [QuickJS-ng](#scripting-with-quickjs-ng). |
| **HAVE_X3D_PHYSICS** | OFF | Set to ON to simulate rigid bodies in X3D scenes. Needs **HAVE_X3D** and [ODE](#rigid-body-physics-with-ode). |
| **HAVE_X3D_DIS** | OFF | Set to ON to send and receive messages of [distributed simulations](#distributed-simulation) in X3D scenes. Needs **HAVE_X3D**, and uses the network. |
| **HAVE_VRML97** | ON | X3D does not depend on VRML97. Add **-DHAVE_VRML97=OFF** to build X3D without it. |
| **COIN_BUILD_TESTS** | ON | Builds the test suite. Add **-DCOIN_BUILD_TESTS=OFF** for a faster build without the tests. |

## Scripting with QuickJS-ng

ECMAScript in X3D scenes is run by [QuickJS-ng](https://github.com/quickjs-ng/quickjs). It is only needed with **HAVE_X3D_SCRIPTING**. Version 0.19.0 has been tested, on Linux.

To build and install it, use the following commands:

`````
git clone --depth 1 --branch v0.19.0 https://github.com/quickjs-ng/quickjs quickjs
cmake -S quickjs -B quickjs_build -DCMAKE_BUILD_TYPE=Release -DCMAKE_POSITION_INDEPENDENT_CODE=ON -DCMAKE_INSTALL_PREFIX=/usr/local
cmake --build quickjs_build --parallel 4
sudo cmake --install quickjs_build
`````

Then add **-DHAVE_X3D_SCRIPTING=ON** to the _cmake_ command which creates the Coin build directory. If QuickJS-ng is installed in another place, also add **-DCMAKE_PREFIX_PATH=** with that directory.

## Rigid Body Physics with ODE

Rigid bodies in X3D scenes are simulated by the [Open Dynamics Engine](https://www.ode.org) (ODE). It is only needed with **HAVE_X3D_PHYSICS**. Without this option, the physics nodes can be read, drawn and written, but the bodies do not move. Version 0.16.2 has been tested, on Linux.

On Ubuntu 24.04, install it with:

`````
sudo apt install libode-dev
`````

Then add **-DHAVE_X3D_PHYSICS=ON** to the _cmake_ command which creates the Coin build directory. If ODE is installed in another place, also add **-DCMAKE_PREFIX_PATH=** with that directory.

ODE is not part of Coin. It can be used under a BSD license, which requires that its copyright notice is included with programs which are distributed with it.

## Distributed Simulation

The nodes for distributed interactive simulation (DIS, IEEE 1278) use the network only with **HAVE_X3D_DIS**. No other library is needed. Without this option, they can be read, drawn and written. It has only been tested on Linux.

By default, scenes can only exchange messages with programs on the same computer. An application which wants to allow other addresses, such as multicast groups, has to set a function with _SoX3DDB::setNetworkCallback()_:

`````
static SbBool allowNetwork(const SbString & address, int port, SbBool writing, void * closure)
{
  return address == "239.1.2.3" && port == 62040;
}

SoX3DDB::setNetworkCallback(allowNetwork, NULL);
`````

## Linux Build Instructions

Use these instructions to build X3D for the Ubuntu 24.04 LTS 64-bit platform.

The required tools and libraries are listed in [Build Dependencies](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Linux#build-dependencies).

### Create and Build Source

To build support for X3D, use the following commands:

`````
cmake -S coin -B coin_x3d_release_build -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=Release -DCOIN_BUILD_DOCUMENTATION=OFF -DHAVE_X3D=ON
`````
This will create the _coin_x3d_release_build_ build directory for X3D.

Now build the source using:

`````
cmake --build coin_x3d_release_build --parallel 4
`````

To install the library and header files, use:

`````
sudo cmake --install coin_x3d_release_build
`````

## Windows 11 Build Instructions

Use these instructions to build using **Visual Studio 17 2022** Makefiles.

>[!Note]
> The X3D-v3.3 branch has not been built on Windows yet, so these instructions are untested.

### Dependencies

Windows platforms require the SuperGLU library for NURBS rendering. Instructions for building SuperGLU can be found at [Visual Studio SuperGLU Build](https://github.com/magic-lantern-studio/coin/wiki/Coin-4.0.0-Build-Instructions-for-Windows#visual-studio-superglu-build)

### Create and Build Source

To build support for X3D, use the following commands:

`````
cmake -S coin -B coin_x3d_release_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DCMAKE_PREFIX_PATH=C:\Coin3D -DCOIN_BUILD_DOCUMENTATION=OFF -DUSE_SUPERGLU=ON -DHAVE_X3D=ON
`````
This will create the _coin_x3d_release_build_ build directory for X3D.

Now build the source using:

`````
cmake --build coin_x3d_release_build --target ALL_BUILD --config Release -- /nologo /verbosity:minimal /maxcpucount
`````

To install the library and header files, use:

`````
cmake --build coin_x3d_release_build --target INSTALL --config Release -- /nologo /verbosity:minimal /maxcpucount
`````

# Resources

* Web3D Organization: https://www.web3d.org/
* X3D Specifications - ISO/IEC-19775-1: https://www.web3d.org/standards/number/19775-1
* Testing and Examples: https://www.web3d.org/x3d/content/examples/Basic/#X3dSpecifications
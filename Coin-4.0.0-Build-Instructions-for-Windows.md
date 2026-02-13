This page describes how to build Coin v4.0.0 for the Windows 11 platform. These instructions use the new CMake build environment (autoconf support has been deprecated). Original instructions may be found on the [BuildWithCMake](https://github.com/coin3d/coin/wiki/BuildWithCMake) wiki page in the coin project.

>[!Note]
> Windows 10 builds may still work, however that platform is no longer being tested with these instructions.

## Table of Contents
* [Build Dependencies](#build-dependencies)
  * [SuperGLU Dependency](#superglu-dependency)
  * [Visual Studio Build Dependencies](#visual-studio-build-dependencies)
    * [Install CMake](#install-cmake)
    * [Install Boost Libraries](#install-boost-libraries)
    * [Install Doxygen](#install-doxygen)
    * [Visual Studio SuperGLU Build](#visual-studio-superglu-build)
  * [MSYS2 Build Dependencies](#msys2-build-dependencies)
    * [Install MSYS2 Toolchain](#install-msys2-toolchain)
    * [Install Dependent Tools and Libraries](#install-dependent-tools-and-libraries)
    * [MSYS2 SuperGLU Build](#msys2-superglu-build)
* [Download the Source](#download-the-source)
* [Run CMake](#run-cmake)
  * [Visual Studio Environment](#visual-studio-environment)
  * [MSYS2 Environment](#msys2-environment)
* [Build Coin](#build-coin)
  * [Visual Studio Build](#visual-studio-build)
  * [MSYS2 Build](#msys2-build)
* [Install Coin](#install-coin)
  * [Visual Studio Installation](#visual-studio-installation)
  * [MSYS2 Installation](#msys2-installation)
* [Build CMake Package](#build-cmake-package)
* [Visual Studio Code](#visual-studio-code)
  * [VS Code Configuration for CMake](#vs-code-configuration-for-cmake)
    * [CMake VS Code Configuration](#cmake-vs-code-configuration)
    * [CMake VS Code MSYS2 Bash Shell](#cmake-vs-code-msys2-bash-shell)
    * [VS Code CMake Troubleshooting](#vs-code-cmake-troubleshooting)
  * [CMake VS Code MSYS2 Tasks](#cmake-vs-code-msys2-tasks)

# Build Dependencies

Install the required tools and development libraries:

* Git
* Microsoft Visual Studio 2022 - required when using "Visual Studio 17 2022" make files with cmake
* MSYS2 - required when using "MSYS Makefiles" make files with cmake
* CMake v3.29.9
* Boost Libraries v1.66.0
* Doxygen v1.14.0

## SuperGLU Dependency

NURBS rendering in Coin relies heavily on GLU 1.3. As Windows does not provide a proper GLU 1.3 implementation in its glu32.lib, you need to build and install superglu before building Coin. Otherwise, you will see tessellation artifacts.

## Visual Studio Build Dependencies

You will need to install Microsoft Visual Studio 2022 to use these instructions.

### Install CMake

Download the CMake installation package, _**cmake-3.29.9-windows-x86_64.msi**_, from [Github Kitware Releases](https://github.com/Kitware/CMake/releases/tag/v3.29.9).

Execute the package and follow the instructions in the installer. Use the default installation directory, _**C:\Program Files\CMake**_.

>[!Note]
> Coin does not support CMake v4.x yet. Also CMake releases later than 3.29.x no longer support the FindBoost module.
> So Windows Coin builds now require CMake version 3.29.9.

### Install Boost Libraries

Download the Boost installation package, _**boost_1_66_0-msvc-14.1-64.exe**_, from [SourceForge](https://sourceforge.net/projects/boost/files/boost-binaries/1.66.0/).

Execute the package and follow the instructions in the installer. Use the default installation directory, _**C:\local**_. The libraries and header files should then be installed in the _**C:\local\boost_1_66_0**_ directory.

Documentation for Boost can be found at **C:\local\boost_1_66_0\index.html**, the local directory where Boost was installed.

### Install Doxygen

Download the Doxygen installation package, _**doxygen-1.14.0-setup.exe**_, from https://www.doxygen.nl/download.html.

Execute the package and follow the instructions in the installer. Use the default installation directory, _**C:\Program Files\doxygen**_.

#### Support for dot graphics

To support doxygen image generation, you will need **dot**. dot is provided in the _Graphvix_ package and can be downloaded from https://graphviz.org/download/.

### Visual Studio SuperGLU Build

To build and install superglu using the Visual Studio Environment, do the following in a **cmd** shell:

`````
(1) git clone --recurse-submodules https://github.com/magic-lantern-studio/superglu.git superglu
(2) cmake -Hsuperglu -Bsuperglu_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D
(3) cmake --build superglu_build --target ALL_BUILD --config Release -- /nologo /verbosity:minimal /maxcpucount
(4) cmake --build superglu_build --target INSTALL --config Release -- /nologo /verbosity:minimal /maxcpucount
`````

To build Coin with superglu you need to add the prefix path of its installation directory **-DCMAKE_PREFIX_PATH=C:\Coin3D** and **-DUSE_SUPERGLU=ON** to the CMake command line, e.g.

`````
cmake -Hcoin -Bcoin_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DCMAKE_PREFIX_PATH=C:\Coin3D -DBOOST_ROOT=C:\Data\Boost-1.56.0 -DCOIN_BUILD_DOCUMENTATION=OFF -DUSE_SUPERGLU=ON
`````

## MSYS2 Build Dependencies

### Install MSYS2 Toolchain

Retrieve the _msys2-x86_64-20251213.exe_ installer from the [MSYS2 Installer](https://www.msys2.org/docs/installer/) web site.

Using this executable, install the toolchain in _C:\msys64_.

### Install Dependent Tools and Libraries

Use the MSYS2 _pacman_ tool to install the dependent tools and libraries. Use the "_pacman -S \<package\>_" command inside the MSYS2 terminal to
install what you need for development.

The following packages should be installed:

`````
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
pacman -S mingw-w64-ucrt-x86_64-cmake
pacman -S mingw-w64-ucrt-x86_64-boost
pacman -S mingw-w64-ucrt-x86_64-doxygen
`````

The results should show something like the following installed packages:

`````
$ pacman -Qe
autotools 2022.01.16-2
base 2022.06-1
base-devel 2024.11-1
diffutils 3.12-1
filesystem 2025.05.08-2
git 2.52.0-2
mingw-w64-ucrt-x86_64-boost 1.90.0-1
mingw-w64-ucrt-x86_64-cmake 4.2.1-1
mingw-w64-ucrt-x86_64-doxygen 1.15.0-2
mingw-w64-ucrt-x86_64-emacs 30.2-7
mingw-w64-ucrt-x86_64-gdb 16.3-1
mingw-w64-ucrt-x86_64-gdb-multiarch 16.3-1
mingw-w64-ucrt-x86_64-libmangle-git 13.0.0.r354.g40ab95d18-1
mingw-w64-ucrt-x86_64-make 4.4.1-4
mingw-w64-ucrt-x86_64-tools-git 13.0.0.r354.g40ab95d18-1
mingw-w64-ucrt-x86_64-winstorecompat-git 13.0.0.r354.g40ab95d18-1
msys2-runtime 3.6.5-1
tree 2.2.1-1
vim 9.1.1957-1
`````

>[!Note]
> Many other, dependent libraries will be installed in addition to the above listing. These additional libraries will be downloaded as needed.

#### Troubleshooting Packages

See the following web sites for package management tips and hints:

* https://www.msys2.org/docs/package-management-tips/
* https://wiki.archlinux.org/title/Pacman/Tips_and_tricks

### MSYS2 SuperGLU Build

To build and install superglu using the MSYS2 Environment, do the following:

`````
(1) git clone --recurse-submodules https://github.com/magic-lantern-studio/superglu.git superglu
(2) cmake -Hsuperglu -Bsuperglu_build -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/c/Coin3D
(3) cd superglu_build
(4) make install
`````

To build Coin with superglu you need to add the prefix path of its installation directory **-DCMAKE_PREFIX_PATH=/c/Coin3D** and **-DUSE_SUPERGLU=ON** to the CMake command line, e.g.

`````
cmake -Hcoin -Bcoin_build -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/c/Coin3D -DCMAKE_PREFIX_PATH=/c/Coin3D -DCOIN_BUILD_DOCUMENTATION=OFF -DUSE_SUPERGLU=ON
`````

# Download the Source

The Coin 4.0.0 source code resides on Github (https://github.com/magic-lantern-studio/coin). It is in a Git repository and the following command can be used to retrieve the source:

````
git clone --recurse-submodules --branch magiclantern https://github.com/magic-lantern-studio/coin coin
````

The source tree will be cloned into the _coin_ directory. Also, the branch will be set to _magiclantern_, bringing in all the modifications made to support the Magic Lantern projects.

# Run CMake

## Visual Studio Environment

Use _cmake_ to generate a build environment with Visual Studio solutions and projects.

The following should be run in a Microsoft **cmd.exe** terminal:

````
cmake -Hcoin -Bcoin_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DBOOST_ROOT=C:\local\boost_1_66_0 -DCOIN_BUILD_DOCUMENTATION=OFF -DUSE_SUPERGLU=ON -DMAGIC_LANTERN=ON
````

This will create a _**coin_build**_ directory containing the build Visual Studio hierarchy. A Visual Studio Solution, **Coin.sln**, will be created as well as the **.vxproj** project files.

>[!Note]
> To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug

## MSYS2 Environment

Use _cmake_ to generate a build environment with MYSYS2 Makefiles.

The following should be run in a MSYS2 terminal:

`````
$ cmake -Hcoin -Bcoin_build -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/c/Coin3D -DCOIN_BUILD_DOCUMENTATION=OFF -DUSE_SUPERGLU=ON -DMAGIC_LANTERN=ON
`````

This will create a _**coin_build**_ directory containing the build Makefile hierarchy.

>[!Note]
> To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug

# Build Coin

## Visual Studio Build

Build the Coin library, **Coin4.dll**. In the Microsoft **cmd.exe** terminal, run:

````
cmake --build coin_build --target ALL_BUILD --config Release -- /nologo /verbosity:minimal /maxcpucount
````
The **Coin4.dll** artifact will be in _coin_build/bin_ and the accompanying library definition, **Coin4.lib**, will be in _coin_build/lib_.

>[!Note]
> Use "_--config Debug_" to build the debug version of the library.

### Troubleshooting

If you see the messages

> Info: Boost.Config is older than your compiler version - probably nothing bad will happen - but you may wish to look
> for an update Boost version.  Define BOOST_CONFIG_SUPPRESS_OUTDATED_MESSAGE to suppress this message.

you may ignore them.

This is not a bug - that's the way it's supposed to work.  It's a gentle, noisy warning that the Boost release you're using
hasn't been tested with that msvc release (Visual Studio 2022).

## MSYS2 Build

Build the Coin library, **libCoin-80d.dll**. In the MSYS2 terminal, run:

`````
cd coin_build
make
`````

The **libCoin-80.dll** artifact will be in _coin_build/bin_ and the accompanying library definition, libCoin.dll.a, will be in _coin_build/lib_.

# Install Coin

## Visual Studio Installation

To install the library, header files and documentation, do the following:

````
cmake --build coin_build --target INSTALL --config Release -- /nologo /verbosity:minimal /maxcpucount
````

>[!Note]
> Use "_--config Debug_" to install the debug version of the library.

The library will be installed in _C:\Coin3D\bin\Coin4.dll_. The header files will be installed in the _C:\Coin3D\include_ directory. HTML pages are populated in the _C:\Coin3D\share\doc\Coin\html_ directory.

## MSYS2 Installation

To install the library, headers files and documentation, do the following:

`````
cd coin_build
make install
`````

The library will be installed in _/c/Coin3D/bin/libCoin_80.dll_. The header files will be installed in the _/c/Coin3D/include_ directory. HTML pages are populated in the _/c/Coin3D/share/doc/Coin/html_ directory.

# Build CMake Package

CPack is a tool within CMake that generates installers and packages for software projects.

cpack.d is not created by default. To create a build environment with cpack.d, add **-DCOIN_USE_CPACK=ON** to the CMake generation command above. For example:

`````
cmake -Hcoin -Bcoin_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_INSTALL_PREFIX=C:\Coin3D -DBOOST_ROOT=C:\local\boost_1_66_0 -DCOIN_BUILD_DOCUMENTATION=OFF -DCOIN_USE_CPACK=ON -DMAGIC_LANTERN=ON
`````

## Install NSIS

If you intend to generate an installation package of the Coin library on Windows, [NSIS](https://nsis.sourceforge.io/Download) is required.

## Create Package

To create a package description for CMake, do the following:

`````
cd coin_build/cpack.d
cpack --config windows.cmake
`````

# Visual Studio Code

You can utilize Visual Studio Code with MSYS2 by following the instructions discussed [here](https://code.visualstudio.com/docs/cpp/config-mingw).

## VS Code Configuration for CMake

After doing the basic MSYS2 integration with VS Code, you will still need to

* Add default CMake configuration to _settings.json__ VS Code file
* Create a VS Code terminal definition for the MSYS2 UCRT64 shell
* Create CMake Release and Debug configurations (see ".vscode/tasks.json" file).

### CMake VS Code Configuration

You will need to configure the VS Code _settings.json_ file to override the default settings. Following is an example:

`````
{
    ....
    "cmake.cmakePath": "C:/msys64/ucrt64/bin/cmake.exe",
    "cmake.additionalCompilerSearchDirs": [
        "C:/msys64/mingw32/bin",
        "C:/msys64/mingw64/bin",
        "C:/msys64/clang32/bin",
        "C:/msys64/clang64/bin",
        "C:/msys64/clangarm64/bin",
        "C:/msys64/ucrt64/bin"
    ],
    "cmake.buildDirectory": "${workspaceFolder}/../coin_build",
    "cmake.generator": "MSYS Makefiles",
    "cmake.installPrefix": "/c/Coin3D",
    "cmake.configureSettings": {
        "COIN_BUILD_DOCUMENTATION": "OFF",
        "USE_SUPERGLU": "ON",
        "MAGIC_LANTERN": "ON"
    },

    ....
}
`````

This will generate a _coin_build_ directory parallel to the Github _coin_ project directory.

### CMake VS Code MSYS2 Bash Shell

In order to use CMake with VS Code you will also want to update the _settings.json_ file to include a terminal definition for the MSYS2 UCRT64 shell.

`````
{
    ...

    "terminal.integrated.defaultProfile.windows": "MSYS2 Bash",
    "terminal.integrated.profiles.windows": {
        "PowerShell": {
            "source": "PowerShell",
            "icon": "terminal-powershell"
        },
        "Command Prompt": {
            "path": [
                "${env:windir}\\Sysnative\\cmd.exe",
                "${env:windir}\\System32\\cmd.exe"
            ],
            "args": [],
            "icon": "terminal-cmd"
        },
        "Git Bash": {
            "source": "Git Bash",
            "icon": "terminal-git-bash"
        },
        "MSYS2 Bash": {
            "path": "C:\\msys64\\usr\\bin\\bash.exe",
            "args": ["--login", "-i"],
            "env": {
                "MSYSTEM": "UCRT64",
                "CHERE_INVOKING": "1",
                "MSYS2_PATH_TYPE": "inherit"
             }
        }
    }

    ...
}
`````

This will allow you to run the CMake build commands inside the VS Code terminal labeled as *bash*. All the packages that were installed in the
above MSYS2 instructions will be available in this terminal shell.

### VS Code CMake Troubleshooting

Additional information regarding the CMake configuration parameters can be found at [CMake Tools for Visual Studio Code](https://vector-of-bool.github.io/docs/vscode-cmake-tools/index.html) web site.

## CMake VS Code MSYS2 Tasks

The _tasks.json_ file (found in the _.vscode_ directory) contains useful tasks for generating the Release and Debug build configurations:

* **build-release** - Create the _coin_build_release_ directory and build the Release configuration
* **build-debug** - Create the _coin_build_debug_ directory and build the Debug configuration
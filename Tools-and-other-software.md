## Visual studio

Development is done with Visual Studio. At Deltares, Visual Studio can be obtained through an MSDN account provided by ICT.

As part of the Visual Studio installation, the following components are necessary.
* _.NET Framework 4.8 development tools_ is part of .NET desktop development workload.
* _MSVC v 143 – VS 2022 C++ x64/x86 build tools_ is part of Desktop development with C++ workload.
* C++ MFC for latest v143 build tools (X86 & x64) is part of Desktop development with C++ workload.
* Python with Pylance 17.0.24138.2

## ReSharper

It’s advised to use ReSharper with Visual Studio. At Deltares, ReSharper can be obtained through a JetBrains account provided by ICT.

## CMake

Although there is a solution file available, it is recommended to work with CMake.
It is necessary to be able to run the Fortran tests, and also if you want to work on Linux or WSL, for example.
Also the build on TeamCity is based on CMake.

CMake is available via https://cmake.org/download/ .

## Google Test

The C++ tests are running using the Google Test framework.
CMake checks if Google test is already available; if not it will download and compile it.

## Python

The python dependencies for the Probabilistic Library interface are very minimal.
The python tests are using the `numpy` and `unittest` modules.
The python notebooks are using the `numpy` and `matplotlib` modules.

## Visual Studio Code

The python notebooks can be run in VS Code.
Before starting VS Code make sure the probabilistic library wheel, `numpy`, `matplotlib` and the jupyter package are installed.

## Fortran

A part of the interface code is in Fortran. If you want to build this interface, you need either the Intel IFX compiler or the gfortran compiler from GCC. When using Intel IFX you need cmake version 3.29 or newer.
Another option is to exclude these test with the cmake option `-DENABLE_Fortran=OFF`.
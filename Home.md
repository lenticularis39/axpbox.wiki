Welcome to the axpbox wiki!

# Getting started with OpenVMS & AXPbox

- [AXPbox README](https://github.com/lenticularis39/axpbox/blob/main/README.md)
- [Installation guide](https://github.com/lenticularis39/axpbox/wiki/OpenVMS-installation-guide)
- [Networking setup](https://github.com/lenticularis39/axpbox/wiki/OpenVMS-Networking-setup)

# Technical details

- [Which operating systems work inside AXPbox?](https://github.com/lenticularis39/axpbox/wiki/Guest-support)
- [Graphics (VGA)](https://github.com/lenticularis39/axpbox/wiki/VGA)

# Contributing

Here are a few guidelines when contributing code. 

## Platform support

The program from which AXPbox forked, `es40` aimed to support a wide range of operating system, including Windows and OpenVMS. It was developed around 2007/2008, which reflects in the coding style. 

AXPbox currently aims to target Unix-like systems in general (which are targeted by POCO POSIX support), but in the future I may change that to whatever Qt Core 5 runs on (I'm currently working on this in the qtcore branch, but I may decide not to do this - also see #7). As of the C++ version - `es40` is written in very generic C++, essentially using it only as "C with classes"; for AXPbox C++11 is fine (and in fact I would like to modify it to include C++11 features as `unique_ptr` and so on). It comes with the cost of dropping support of some platforms that don't have a C++11 compiler, but I consider this less important.

(Another fact is the version of CMake used doesn't build without C++11, so I can't build it for example on my Mac OS X Leopard machine, so one could say it's kind of required even now.)

- Language Standard: C++ 11 (for compatibility with platforms that lack modern compilers, please don't pull in C++17/20 or libraries like boost).
- Compilers: 
  - GCC
  - Clang
  - MSVC
- Operating systems (with above compilers)
  - Windows 
  - Linux
  - OS X
  - *BSD?

Prefer C++ functions over C style functions when contributing. (`std:cerr` instead of `fprintf` and `ifstream` instead of `FILE*`).

## Rebase vs merge?

- If you want to pull in the current master branch in your working branch, please rebase.
- Pull requests will most often be merged in main.

## Code style

There is a `clang-format` file in the project, please use that.
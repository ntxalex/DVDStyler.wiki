DVD Styler is a cross-platform application and can be difficult to build across toolchains.
This document is an index for platform-specific guides and in-progress platform stubs.

## Required Tools
DVDStyler uses the GNU autotools build system. DVDStyler can be built entirely from the command line, no IDE needed.

You can also open the project in other IDEs; [Code::Blocks](http://www.codeblocks.org) (`DVDStyler.cbp`) and Dev-C++ (`DVDStyler.dev`) project files are provided. Visual Studio Code is also supported.
## macOS
For macOS you have two choices for dependency management: Homebrew or MacPorts. Each has tradeoffs that are discussed in the platform-specific documents.

Currently the MacPorts setup is broken - only the Homebrew proces will yield a successful build. 

[Homebrew build instructions](BUILD-MACOS-HOMEBREW)

[MacPorts build instructions](BUILD-MACOS-MACPORTS)

## Windows
 [Windows build instructions](BUILD-WINDOWS)
## Linux
[Linux build instructions](BUILD-LINUX)
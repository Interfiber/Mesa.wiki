## Pkg-Config Integration
Pkg-Config is a utility for Linux which allows location of libraries. Mesa supports Pkg-Config via the use of the ```PackagePkgConfig``` macro.

## Pkg-Config Example [Bash]
Pkg-Config can be used on the command line like follows

Requesting linker and compiler flags for the vulkan loader
```bash
pkg-config --libs --cflags vulkan
```

## Pkg-Config Example [Mesa]
The following is a short snippet of a project which uses Pkg-Config
```
// Use Package for Mesa projects
// Use PackageCMake for CMake projects
// Use PackagePkgConfig for Pkg-Config libraries to import
%Packages
{
   %Package CoreDraw
   %PackageCMake SDL SDL3
   %PackagePkgConfig Vulkan
}
```
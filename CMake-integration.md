# CMake integration
When using Mesa we may wish to include CMake projects, we can do this by using the ```%ImportCMake```, and ```%PackageCMake``` macros.

## Workspace Example
```

// .. snip ..

// CMake packages

%ImportCMake vendor/sdl

// Mesa packages

%Import MyProject.msa
```

## Project Example
PackageCMake takes two options, first is the name of the CMake project directory, the second is the name of the library to link
In this case I have SDL cloned into the SDL folder, and I wish to link against the SDL3 library inside it.
```

// .. snip ..

%Packages
{
   %Package OtherLib
   %PackageCMake SDL SDL3
}
```

## Resolving CMake Artifacts
During the build step CMake will output the binaries it produces into the projects folder under the ```.msacmakeimport``` folder. When we use ```PackageCMake``` we import libraries from this folder as if they we're libraries produced by Mesa. Below is some pseudocode of how names are transformed into library names

```
LibName := SDL3
CMakeDir := SDL/.msacmakeimport

LibPath := SDL/.msacmakeimport/lib + LibName

if (Win32)
   LibPath := LibPath + ".dll"
else
   LibPath := LibPath + ".so"
end

if !FileExists(LibPath)
   if (Linux)
      LibPath.ReplaceExtension(".a")
   else
     LibPath.ReplaceExtension(".lib")
   end

  if !FileExists(LibPath)
    # No library found!
  end
end

FinalLibPath = ResolveLinksRecursive(LibPath)

```
The FinalLibPath is then copied into the projects bin folder, along with any other files incountered when resolving the files symlink.
Resolving symlinks looks like the following(in C++):
```c++
 while (std::filesystem::is_symlink(libFile)) {
        libFile = std::filesystem::path(libFile.parent_path()) / std::filesystem::read_symlink(libFile);

        LOG("Resolved path to: %s\n", libFile.c_str());

        std::filesystem::path outFile(binDir / libFile.filename());

        if (std::filesystem::exists(outFile)) {
            std::filesystem::remove(outFile);
        }

        std::filesystem::copy(libFile, outFile);

        libFinal = libFile.filename();
}
```


## Notes
* When importing a CMake project the configuration, and build step will have to be ran during Makefile generation, this makes the Makefile non-portable!
* If you're library isn't being detected with PackageCMake macro see the resolving CMake artifacts section
* Importing CMake projects requires CMake to be installed, along with the all required dependencies the project may require
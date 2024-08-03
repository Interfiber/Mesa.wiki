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
```

// .. snip ..

%Packages
{
   %Package OtherLib
   %PackageCMake SDL2
}
```

## Notes
* When importing a CMake project the configuration step will have to be ran during Makefile generation, this makes the Makefile non-portable!
* Importing CMake projects requires CMake to be installed, along with the all required dependencies the project may require
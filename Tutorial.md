## Mesa tutorial

## Creating a Build.msa file
In the top-level project folder create a file named ```Build.msa```.
Below is some sample content for it
```
// Set the workspace name to Example, you can use whatever you want
%Workspace Example

// Declare some global variables
%Variable Global.OptimizationMode O3
%Variable Global.EnableDebugSymbols true

// Set workspace-level configuration
// Use Clang++ as our compiler
// Output binaries to bin/
// Enable color in the created Makefile
// Set the C++ standard to 17
%Config
{
	%Property CompilerName Clang++
	%Property BuildDirectory bin
	%Property EnableColor true
        %Property C++Standard 17
}

// Import project files that this workspace will contain
%Import TestProject.msa

// Import compiler definitions
%Import data:Compilers.msa
```

## Creating our project file
Create a file for your project, in this example it will be ```TestProject.msa```.
Below is some example content
```
// Name our project Test Project
%Project Test Project

// Compiler-constants
%CompilerDefine BUILD_UNIX $CTime.UnixTimestamp
%CompilerDefine BUILD_DATE $CTime.Formatted

/// Include the folder "include"
%Include include

// Here we list all of the files we wish to compile into our project
%Files
{
	%File Mesa.cpp
	%File MesaParser.cpp
	%File MesaMakefileGenerator.cpp
	%File MesaProcessor.cpp
}

// Project-level config
// Set the EXE output name
// Set the optimization mode
// Enable/Disable debug symbols
%Config
{
	%Config OutputName TestProject
	%Config OptimizationMode $Global.OptimizationMode
	%Config EnableDebugSymbols $Global.EnableDebugSymbols
}
```
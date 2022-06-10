# Cherry Crisis

## 3D game engine for Windows

**[Cherry Crisis](https://gitlabstudents.isartintra.com/projets/2021_gp_2025_engine_gp_2025_engine-cherrycrisis/-/wikis/home) is a game engine to create 3D games with non-euclidean spaces.**

## Getting the engine

### Compiling the Engine from source

Clone the source code from Git.\
Open the solution **CherryCrisis/CHERRYCRISIS.sln** in Visual Studio.\
Make sure the project **CherryEditor** is set as Startup Project in the filters.\
Compile and launch in **Release x64**.

WARNING: If Visual Studio shows an error message about .Net not being up to date, install the last version with the Visual Studio installer 
 
### Using the scripting system

Create a C# script in the AssetBrowser of the Engine's editor.

For auto-detection of the script:\
Make sure to close any instance of **CherryScripting.sln**\
Double click to open it in the solution **CherryCrisis/x64/Sandbox/CherryScripting.sln** Visual Studio.

Else add the script file manually from the Windows Explorer in the solution.

### Other useful information

When modifying an asset other than a script you might need to reload it manually by Right-Clicking on in the Asset Browser and clicking on Reload.
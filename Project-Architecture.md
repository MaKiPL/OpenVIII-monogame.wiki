# Summary
This page contains various information about the project architecture used in OpenVIII.

## Sub-Projects
The project is separated into the following sub-projects:
* Core
* Encoding
* Testing
* OpenGL
* DirectX

### Core
The core-subproject contains all the engine-internal logic, like parsing the game-assets, audio-management, game-state-handling, rendering, etc. - The core project references MonoGame.Framework.Portable and the encoding-subproject.

### Encoding
// TODO

### Testing
This subproject contains NUnit-Tests and the NUnit-TestRunnerAdapter in order to execute them from JetBrains-Rider / Visual Studio. The testing-subproject only references core and the NUnit-libraries.

### OpenGL
The OpenGL-subproject containts only the launcher-code of the opengl-application - it references core and the corresponding monogame-libraries.

### DirectX
The OpenGL-subproject containts only the launcher-code of the directx-application - it references core and the corresponding monogame-libraries.

#### Additional Resources / Information
* Language-Version: C#-7.0
* NuGet used for dependency-management
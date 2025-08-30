# Natives
QuickGL needs the native libraries for GLFW in order to function correctly<br>
It also needs the OpenAL natives if you plan to use anything related to it<br>
If you are on **Windows x64**, QuickGL already has the necessary natives bundled

## GLFW
You can obtain the source code or pre-compiled GLFW builds from [their website](https://www.glfw.org/)<br>

>[!IMPORTANT]
>Please note, that if you are planning to build GLFW from source<br>
>GLFW's default CMake configuration builds a static library (`.lib`, `.a`, etc)<br>
>QuickGL **needs a dynamic library** in order to be able to load GLFW (`.dll`, `.so`, etc)

## OpenAL
This is not necessary if you are just getting started or don't need sound, but it's good to have<br>
### Windows
There are 2 main implementations for OpenAL:
- [Creative Labs](https://www.openal.org/downloads/)
- [openal-soft](https://github.com/kcat/openal-soft/releases)

>[!NOTE]
>QuickGL ships the Creative Labs implementation

If you want a more maintained option, you should go with [openal-soft](https://github.com/kcat/openal-soft)
>[!TIP]
>The library is available under the `bin\` folder inside the release ZIP archive<br>
>Pick your architecture and then rename the dll inside from `soft_oal.dll` to `OpenAL32.dll`

### Linux
Your distro's package manager should have OpenAL<br>
Debian-based distributions usually can install it via `libopenal1`
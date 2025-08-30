# Read this before doing anything
QuickGL is not a framework because everything is still done with GLFW/GL API calls<br>
It does all the heavy lifting of loading GLFW, OpenGL and OpenAL for you, but after that,
you are on your own

# Prerequisites
- [Git](https://git-scm.com/)
- [.NET 8.0+ SDK](https://dotnet.microsoft.com/en-us/download) (your IDE should manage this for you)
- GLFW
- OpenAL (not required, but recommended)

# Natives
QuickGL comes bundled with GLFW and OpenAL natives for Windows x64<br>
If you want to bring your own or aren't on Windows x64, then read below

## GLFW
You can obtain the source code or pre-compiled GLFW builds from [their website](https://www.glfw.org/)<br>

>[!IMPORTANT]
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

# Let's start
After getting the necessary prerequisites, you can go to [[the next step|Your-first-OpenGL-project]]


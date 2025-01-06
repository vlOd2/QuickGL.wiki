# Read this before doing anything
QuickGL is not a framework because everything is still done with GLFW/GL API calls<br>
It does all the heavy lifting of loading GLFW and OpenGL for you, but after that,
you are on your own

However, it does provide some utilities to help you out with repetitive tasks:
- `QGLString`, to ease the interop between native strings (`byte*`) and managed strings
- `QuickGL::ToPtr`, to help you use the fast stack memory (`stackalloc`) with GLFW/GL functions
- `Input`, a wrapper around GLFW for keyboard and mouse input

>[!NOTE]
>All of these are optional and you can just use QuickGL for the bindings just fine without them

# Prerequisites
- [Git](https://git-scm.com/)
- [.NET 8.0+ SDK](https://dotnet.microsoft.com/en-us/download) (your IDE should manage this for you)
- GLFW natives

# Getting GLFW natives
Since QuickGL only provides bindings for GLFW and not any actual code, you still need the native library to be able to use them<br>
You can obtain them from [GLFW's website](https://www.glfw.org/) or get the source code and build them yourself also from their website

>[!IMPORTANT]
>GLFW's default CMake configuration builds a static library (`.lib`, `.a`, etc)<br>
>QuickGL **needs a dynamic library** in order to be able to load GLFW (`.dll`, `.so`, etc)

# Let's start
After getting the necessary prerequisites, you can go to [[the next step|Your-first-OpenGL-project]]


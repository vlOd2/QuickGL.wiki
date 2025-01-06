# Create a new project
All of these steps can will be done differently depending on your IDE, platform, etc<br>
So to give you an idea, we will be doing all of them using the dotnet CLI<br>
These steps will be done on Linux, but they are pretty similiar to Windows

## 1. Create a new folder for your project
```shell
$ mkdir MyFirstGLGame
$ cd MyFirstGLGame
```

## 2. Initialize a Git repository and link QuickGL (recommended)

The recommended way to use QuickGL is to add it as a [Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules)<br>
```shell
$ git init
$ git submodule add https://github.com/vlOd2/QuickGL.git
```

You may also directly clone QuickGL inside your working tree
```shell
$ git clone https://github.com/vlOd2/QuickGL.git
```

## 3. Setup a .NET solution and project
```shell
$ dotnet new sln
$ dotnet new console -o MyFirstGLGame/ -f net8.0 --use-program-main
$ dotnet sln add MyFirstGLGame/MyFirstGLGame.csproj
```

## 4. Configure .NET project

We need to configure the .NET project we just created in order to reference QuickGL and enable unsafe code
Open up `MyFirstGLGame.csproj` inside the `MyFirstGLGame` folder with your favourite text editor

Add the following to the end of the only `PropertyGroup` block:
```xml
<ItemGroup>
  <ProjectReference Include="..\QuickGL\QuickGL\QuickGL.csproj" />
</ItemGroup>
```

>[!TIP]
>Make sure to keep the spacing consistent

Then, right before the end of the previously mentioned `PropertyGroup` block, add the following:
```xml
<AllowUnsafeBlocks>true</AllowUnsafeBlocks>
```

Your project file should look like this in the end:
```xml
﻿<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\QuickGL\QuickGL\QuickGL.csproj" />
  </ItemGroup>

</Project>
```

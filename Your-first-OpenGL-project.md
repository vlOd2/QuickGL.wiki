# Create a new project
All of these steps can will be done differently depending on your IDE, platform, etc<br>
So to give you an idea, we will be doing all of them using the dotnet CLI<br>
These steps will be done on Linux, but they are pretty similiar to Windows

1. Create a new folder for your project
```shell
$ mkdir MyFirstGLGame
$ cd MyFirstGLGame
```

2. Initialize a Git repository and link QuickGL (recommended)

The recommended way to use QuickGL is to add it as a [Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules)<br>
```shell
$ git init
$ git submodule add https://github.com/vlOd2/QuickGL.git
```

You may also directly clone QuickGL inside your working tree
```shell
$ git clone https://github.com/vlOd2/QuickGL.git
```

3. Setup a .NET solution and project
```shell
$ dotnet new sln
$ dotnet new console -o MyFirstGLGame/ -f net8.0 --use-program-main
```


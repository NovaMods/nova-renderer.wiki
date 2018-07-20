# Important
### Nova is not performant **yet**
Nova is still very early in development. Performance is important but it is far from the only concern. Talking about performance now is like talking about where a three-month-old baby will go to college when she's eighteed. It's important, yet, but there's more pressing concerns

### Nova is incomplete
Not everything has been implemented. Nova doesn't have feature parity with vanilla Minecraft and doesn't have anywhere near all the things I want it to have. At the time this document was written Nova renders the main menu's GUI and the terrain of a Minecraft world. Entities, the sky, even the background in the main menu are not implemented

### Nova is buggy
Nova is basically in an alpha state, which means that it's full of bugs. If you run Nova, be prepared for crashes and other bugs

# IF YOU ARE NOT A DEVELOPER, YOU SHOULD DOWNLOAD A RELEASED VERSION
Compiling Nova yourself will not give you early access to any features - it'll give you an even more unstable mod, and you'll go through a lot of pain just for that. Unless you're going to be contributing to the development of Nova, you should download the latest version from the Releases tab

With that in mind, let's get started!

***
# Running and building
## Preparing
You need a few things to run nova:
1. the [VulkanSDK](https://vulkan.lunarg.com/sdk/home) (Or via your package manager)
2. Windows only: [MinGW-W64](https://sourceforge.net/projects/mingw-w64/) (**be sure to select threading model posix while installing!**)
3. Linux only: Development libraries for your windowing system (X11 etc)
4. Git
5. GCC 7 (its the only official supported one, however later versions may work, clang might also work)
6. [CMake](https://cmake.org/download/) (Or via your package manager)
7. [Python 2.7](https://www.python.org/downloads/release/python-2715/) (Or via your package manager, do not use 3 for now!)

Now you are ready for compiling nova. The steps below are valid for windows and linux, but may need to be adjusted a little bit for the system. Its assumed that you have a little bit experience when it comes to using commands.
```bash
git clone --recurse-submodules -b vulkan https://github.com/NovaMods/nova-renderer # Downloads this repo into nova-render, at the moment we are cloning the vulkan branch
cd nova-renderer
cd mod
gradlew setupDecompWorkspace
```
You are now in the forge mod root directory.

## Running
Things get much simpler from here.
Just run `gradlew runClient` and watch the magic happen. When this is executed for the first time it may take a long while. After that it gets much faster when being run again.
Run it after you've made changes to the code.

## Building
Run `gradlew build` to build a release jar. You'll find the jars in build/libs/, the one you want is the one that ends with `-all` (for example `nova-renderer-1.0-SNAPSHOT-all.jar`)
You can now put this jar in the mods folder and use it with forge 1.12.
The jar you have built will only run on your OS, so a jar built on Windows will not work on Linux. See below how to make it run everywhere.

## Cross building
This is an expert section. Cross building is only possible on a 64bit Linux. You'll need mingw-64 for that. <br>
On Ubuntu install `mingw-w64 mingw-w64-x86-64-dev` and make sure the following command runs fine:
```
x86_64-w64-mingw32-gcc-posix --version
```
it should give you something like
```
x86_64-w64-mingw32-gcc-posix (GCC) 7.3-posix 20180506
Copyright (C) 2017 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```
If that works  fine move on. The next thing is a bit tricky. You need a copy of `vulkan-1.dll`, you can get it from the installation of the VulkanSDK under windows. Its up to you how to get this file, we are not allowed to ship it.
Got it? Good.
In your `mod` folder under the repo root create a file called `private-data.gradle`. Put the following in it:
```groovy
VulkanDllLocation = "<path/to/your/vulkan-1.dll>"
```
You should be able to run `./gradlew build -PenableCrossBuild`
Iif it works you should again have a jar in build/libs that ends with -all. And it is going to work on all platforms!

### A note about OSX
MacOS does not officially support Vulkan, so Nova does not support MacOS

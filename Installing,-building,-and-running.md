So, you want to run Nova, eh? There's a couple things you need to know:

### Nova is not performant **yet**
Nova is still very early in development. Performance is important but it is far from the only concern. Talking about performance now is like talking about where a three-month-old baby will go to college when she's eighteed. It's important, yet, but there's more pressing concerns

### Nova is incomplete
Not everything has been implemented. Nova doesn't have feature parity with vanilla Minecraft and doesn't have anywhere near all the things I want it to have. At the time this document was written Nova renders the main menu's GUI and the terrain of a Minecraft world. Entities, the sky, even the background in the main menu are not implemented

### Nova is buggy
Nova is basically in an alpha state, which means that it's full of bugs. If you run Nova, be prepared for crashes and other bugs

# IF YOU ARE NOT A DEVELOPER, YOU SHOULD DOWNLOAD A RELEASED VERSION
Compiling Nova yourself will not give you early access to any features - it'll give you an even more unstable mod, and you'll go through a lot of pain just for that. Unless you're going to be contributing to the development of Nova, you should download the latest version from the Releases tab

With that in mind, let's get started!

### Before we start...
Nova relies on a number of other programs being installed onto your hard drive:
* C++ compiler - Right now, Nova only compiles with GCC or clang. If you're on Linux you can install these through your package manger, but on Windows your best bet is installing MinGW-w64. I (DethRaid) use version `x86_64-7.2.0-posix-seh-rt_v5-rev1` - any newer version should work fine
* [Vulkan SDK](https://lunarg.com/vulkan-sdk/) - Nova is a Vulkan renderer, so you need Vulkan
* [Git](https://git-scm.com/) - download Nova and dependencies
* [CMake](https://cmake.org/download/) - build C++ code
* [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) - (in case you didn't already have it)
* IntelliJ - You'll need some way to edit Java code, and the development team all uses IntelliJ. Use this and you won't run into problems that no one knowns how to solve
* CLion - Again, not strictly required, but this is what the dev team uses to edit C++ code

### Installation of Programs:
#### MinGW-w64 (Windows only)
MinGW has a nice installer that guides you through everything. Before sure you've selected version 7.2.0 rev1 or higher, a posix thread model and a seh exception model, and install!

#### Git (Windows instructions)
Download the git installer and go through the installation process. Be sure to select that you want to either add git to the PATH for the current user or that it should be added to the PATH system-wide

On Linux you can install `gcc` and `git` through your system's package manager

All other programs should install without any required option changes.

### Clone the Git Repo
`cd` to your favorite directory and type `git clone https://github.com/NovaMods/nova-renderer.git`. This will download the Nova project files onto your computer. Then, type in `cd nova-renderer`. This will set your current working directory (CWD) to the directory where Nova is.

### Set up Nova
From the directory where you downloaded Nova, type `cd mod`, then `./gradlew setupDecompWorkspace`. This will set up Forge for Miencraft 1.12.2. Once that command finishes, open the `build.gradle` file in the `mod` directory in IntelliJ. Be sure to tell IntelliJ to open it as a project, not as a single file. When you see the popup for the Gradle project settings, check "Enable auto-refresh" and click "Ok". When IntelliJ finishes importing the project close it. Go back to your command line and type in `./gradlew genIntellijRuns`. This will generate run targets for IntelliJ. When that finishes open IntelliJ again and note the `Minecraft Client` and `Minecraft Server` run targets. You can ignore `Minecraft Server` since Nova is a client-only mod.

From your command line, type in `git submodule init`, then `git submodule update`. This will fetch Nova's dependencies and will take some time

One last thing - Forge's splash screen makes a lot of OpenGL calls, which crashes since Nova removes Minecraft's OpenGL context. You need to disable Forge's splash screen by opening the file `run/config/splash.properties` and changing the line `enabled=true` to `enabled=false`

### Compile Nova's Native Code
Open the directory `native/src` in CLion. CLion may or may not import the CMakeLists.txt. If it doesn't, make a minor edit to the CMakeLists.txt file (such as changing from a debug build to a release one) and CLion should offer to enable auto-reloading of the CMake file.

When the CMake file is loaded, select the `nova-renderer` build target from the drop-down in the upper right. Compile this build target through either pressing `CTRL+F9` or using the menu. This will take some time since Nova has many dependencies.

After CLion is done compiling Nova, copy the files `libnova-renderer.dll` and `libnova_profiler.dll` (if you're on Windows) or `libnova-renderer.so` and `libnova_profiler.so` (if you're on Linux) to the `run` folder in the root of the Nova repository

### Run Nova
Go back to IntelliJ and run the `Minecraft Client` run target. The Minecraft window will open, and it will show pure white for a time. After a little bit you'll see the main menu. The rotating background won't be present, just a pure blue background. The buttons and text should all render nicely, though

From here you can mess around in the menus or load into a world. Be aware that you may run into a lot of crashes 

If you encounter any sort of error or crash, please create [a GitHub issue](https://github.com/NovaMods/nova-renderer/issues/new) with as much information as possible - describe what happened and what you expected to happen, include the `nova.log` and `latest.log` files from your log directory, etc
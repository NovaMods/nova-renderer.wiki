So, you want to run Nova, eh? There's a couple things you need to know:

- Nova is in a super early state. 

- Even if you do see the Nova window, the only thing you might see in it is a bunch of chunks being slowly rendered and some broken sprites

- Basically, temper your expectations. The fact that there's a build script does not by and stretch of the imagination mean that Nova is in a useful state. I'm not trying to discourage you from running Nova - I want you to run Nova, so I can see areas where the build script doesn't hold up - I just want to make sure you're aware of the current state of Nova so you don't expect it to do things that it can't yet do

With that in mind, let's get started!

### Before we start...
Nova relies on a number of other programs being installed onto your hard drive:
* [Visual Studio: Community Edition 2017](https://www.visualstudio.com/vs/whatsnew/) - (edit this part)
* [Vulkan SDK](https://lunarg.com/vulkan-sdk/) - required to compile GLFW
* [Git](https://git-scm.com/) - download Nova and dependencies
* [CMake](https://cmake.org/download/) - build C++ code
* [Gradle](https://gradle.org/gradle-download/) - build Java code
* [Minecraft 1.10](https://minecraft.net/en-us/download/) - You have to run Minecraft 1.10 at least once before trying to set up Nova, otherwise you won't be able to run Nova and you'll get a million errors
* [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) - (in case you didn't already have it)


#### Installation of Programs:
#### Visual Studio
Open up the installer, and it will prompt you on which version to install, Select "Community 2017" and proceed to installing workloads. Tick the check-box for "Desktop Development with C++" and let it install. 

#### Gradle
Download the Gradle 4.0 zip and extract it. You should find a folder called "gradle-4.0", place that folder in 
`C:/Program Files`.

#### Git
Download the git installer and go through the installation process. Note that nothing should be changed, and all default options should be selected during the install.

All other programs should install without any required option changes.

### Setting up PATH variables

Right click the Windows Logo (Typically located in the bottom left corner of your screen) and select System. In the right column under "Related Setting" Click on "System info". Once it opens a window in control center, click "Advanced system settings". Once the System Properties window opens, click on the Advanced tab, and find "Environment Variables"

Select "Path" and click edit, Select New and paste this `C:\Program Files\gradle-4.0\bin` into the text box. Select new again and paste `C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\Bin\` into the new text box.

That's all for setting up PATH variables, now to set up PowerShell.

### PowerShell
To start, open up windows search and look for "PowerShell", and right click on the program to run as administrator. Running as an administrator starts us in the directory `C:\WINDOWS\system32>`, we don't want that. So type `cd C:\Users\(your username here)`

Next, we need to allow PowerShell to run unsigned scripts by typing these two commands: `Set-ExecutionPolicy Restricted -Scope CurrentUser -Force` and `Set-ExecutionPolicy Unrestricted -Scope Process -Force`

PowerShell is now set up and ready to go!

### Clone the Git Repo
Make sure your location is `C:\Users\(your username here)` and type `git clone -b chunks https://github.com/NovaMods/nova-renderer.git`. This will download the Nova project files onto your computer. Then, type in `Set-Location nova-renderer`. This will set your current working directory (CWD) to the directory where Nova is.

### Set up Nova
From the directory where you downloaded Nova, type `.\nova.ps1 -setup`. This will download and extract MCP, decompile Minecraft 1.10, and move all the MCP files to the correct location, inject the Nova hooks into the decompiled Minecraft, and download all the C++ dependencies. This should do everything it needs to.

### Compile Nova
Navigate to the directory that you downloaded Nova to using the steps above, and type in `..\nova.ps1 -build -buildEnvironment msvc`. This will compile Nova.

### Run Nova
There's two ways to run Nova: through Gradle(perferred), and through Intellij.

#### Gradle
Open up your favorite terminal(PowerShell works as well), navigate to Nova's root directors, and type in `./gradlew runNova`.

#### IntelliJ
Download IntelliJ, then import the gradle project. You'll want to create a new run configuration. The main class should be `Start` with no package qualifiers, and the working directory should be `jars`. There's a good chance you'll want to set `java.library.path` to `versions/1.10/1.10-natives` as well. You can then run that run configuration. Assuming everything works properly (it probably doesn't) you'll see the Minecraft window pop up, along with another window. Once Minecraft has fully loaded, the other window should show pink rectangles in the same shape and location as the GUI buttons in Minecraft. Congradulations, you're running Nova!

## Troubleshooting
There's one program you absolutely DO NOT want on your system: Nvidia driver 378.49. That driver will cause many Java/OpenGL applications to fail, including Nova. If you have that driver installed, rollback (or upgrade, once they get it fixed I guess) before running Nova
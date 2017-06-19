So, you want to run Nova, eh? There's a couple things you need to know:

- Nova is in a super early state. I have no expectation that you'll even see the Nova window, even if everything else runs properly
- Even if you do see the Nova window (you'll know because there will be two windows: one with Minecraft and one not), the only thing you might see in it is a bunch of rectangles. These will hopefully line up to the GUI buttons in Minecraft, but I can't guarantee that at this point.
- Basically, temper your expectations. The fact that there's a build script does not by and stretch of the imagination mean that Nova is in a useful state. I'm not trying to discourage you from running Nova - I want you to run Nova, so I can see areas where the build script doesn't hold up - I just want to make sure you're aware of the current state of Nova so you don't expect it to do things that it can't yet do

With that in mind, let's get started!

### Set up your environment
#### PowerShell
Chances are, you've never used Windows PowerShell before. If you have, and if you can run scripts on it, you can skip this section and just open PowerShell.

First things first: open PowerShell. You can do this by opening your Start menu and finding the "Windows PowerShell" folder. Click on the link that says "Windows PowerShell". On Windows 10 it should look like this:

![PowerShell in the Windows 10 Start Menu](http://i.imgur.com/HJTWQ3I.png)

You'll see a window with a blue background and white text. Something like this:

![Powershell](https://i-msdn.sec.s-msft.com/dynimg/IC816797.png)

By default, PowerShell can't run scripts. This isn't any good for us, since Nova uses a PowerShell script to manage its build lifecycle. Not to worry, though, there's a simple command we can use to enable scripts:

`Set-ExecutionPolicy RemoteSigned -Scope Local`

This will tell PowerShell to run local scripts, and to ask you before running unsigned scripts from places like e-mail. It will only set this for your user account.

Close PowerShell. We're going to be changing some environment variables pretty soon, and if PowerShell is open then it won't be able to use the values we set.

Now PowerShell is ready to go!

#### Build Environment
If you want to build Nova, you're going to have to set up an environment to build Nova in. Luckily for you, this is pretty simple.

I (DethRaid) use MinGW 64 5. We will eventually support Visual Studio 2015, but not yet. So, you'll need to install MinGW 64. If you already have MinGW 64 version 5 or later installed (gcc version 4.9 or later) then you're good to go and you can skip this step.

Installing MinGW 64 is easy: download the installer from [the MinGW SourceForge page](https://sourceforge.net/projects/mingw-w64/). Run the installer, and be sure the select a MinGW version that's version 5 or greater. The other settings, like exception model and thread model, aren't terribly important. I use posix threads and seh exceptions, if you want the same settings. 

After that, we'll have to set your Windows PATH to include MinGW's installation directory. If we don't do that, you won't be able to compile Nova. You're going to have to find the directory where MinGW 64 installed to (it's probably C:\Program Files\mingw-w64), find the `bin` directory in there (you'll have to go down a few levels, but there should only be one folder per level), copy the full path to the `bin` directory (including the `bin` directory) and put that in your PATH. I won't walk you through that, because the steps are longer that I feel like typing, but there's some good instructions [at this link](http://www.computerhope.com/issues/ch000549.htm).

To verify that you set the PATH for MinGW correctly, close PowerShell and re-open it. Closing and re-opening PowerShell makes it read your updated PATH variable. Type in `mingw32-make --help`. You should see a bit of text talking about the command line options for mingw32-make. If it says something like "command not found" then your PATH isn't set correctly (or you didn't re-start PowerShell). Be sure to close PowerShell when you're done.

At this point, you should have a PowerShell that can run scripts, and a MinGW whose commands are accessible from within PowerShell. We're almost ready to set up Nova.

#### Other Programs
Nova relies on a number of other programs being present on your hard drive:

* [Vulkan SDK](https://lunarg.com/vulkan-sdk/) - required to compile GLFW
* [Git](https://git-scm.com/) - download Nova and dependencies
* [CMake](https://cmake.org/download/) - build C++ code
* [Gradle](https://gradle.org/gradle-download/) - build Java code
* [Minecraft 1.10](https://minecraft.net/en-us/download/) - You have to run Minecraft 1.10 at least once before trying to set up Nova, otherwise you won't be able to run Nova and you'll get a million errors

That should be it; your environment is now set up for building Nova. If you follow all these steps and Nova doesn't compile, be sure to let me know. There's a link to our Discord in this project's readme; that's the best place to contact me.

### Clone the Git Repo
Open up PowerShell. Navigate to wherever you want to put the Nova development files (anywhere within your user folder is fine. Putting it in system32 will probably cause problems). Type in `git clone https://github.com/NovaMods/nova-renderer.git`. This will download the Nova project files onto your computer. Then, type in `Set-Location nova-renderer`. This will set your current working directory (CWD) to the directory where Nova is.

### Set up Nova
From the directory where you downloaded Nova, type `.\nova.ps1 -setup`. This will download and extract MCP, decompile Minecraft 1.10, and move all the MCP files to the correct location, inject the Nova hooks into the decompiled Minecraft, and download all the C++ dependencies. This should do everything it needs to.

#### C++ Runtime DLL
There's one more thing. Go to your MinGW bin directory from a little earlier. There should be a file called `libstdc++-6.dll` in your MinGW 64 bin directory. Copy that file into the `jars/versions/1.10/1.10-natives` directory inside your Nova directory.

### Compile Nova
Open PowerShell and navigate to the directory that you downloaded Nova to in Step 2. Type in `.\nova.ps1 -build`. This will compile Nova.

### Run Nova
There's two ways to run Nova: through Gradle, and through Intellij.

#### Gradle
Open up your favorite terminal, navigate to Nova's root directors, and type in `./gradlew runNova`.

#### IntelliJ
Download IntelliJ, then import the gradle project. You'll want to create a new run configuration. The main class should be `Start` with no package qualifiers, and the working directory should be `jars`. There's a good chance you'll want to set `java.library.path` to `versions/1.10/1.10-natives` as well. You can then run that run configuration. Assuming everything works properly (it probably doesn't) you'll see the Minecraft window pop up, along with another window. Once Minecraft has fully loaded, the other window should show pink rectangles in the same shape and location as the GUI buttons in Minecraft. Congradulations, you're running Nova!

## Troubleshooting
There's one program you absolutely DO NOT want on your system: Nvidia driver 378.49. That driver will cause many Java/OpenGL applications to fail, including Nova. If you have that driver installed, rollback (or upgrade, once they get it fixed I guess) before running Nova
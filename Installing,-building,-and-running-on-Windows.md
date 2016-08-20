So, you want to run Nova, eh? There's a couple things you need to know:

- Nova is in a super early state. I have no expectation that you'll even see the Nova window, even if everything else runs properly
- Even if you do see the Nova window (you'll know because there will be two windows: one with Minecraft and one not), the only thing you might see in it is a bunch of rectangles. These will hopefully line up to the GUI buttons in Minecraft, but I can't guarantee that at this point.
- Basically, temper your expectations. The fact that there's a build script does not by and stretch of the imagination mean that Nova is in a useful state. I'm not trying to discourage you from running Nova - I want you to run Nova, so I can see areas where the build script doesn't hold up - I just want to make sure you're aware of the current state of Nova so you don't expect it to do things that it can't yet do

With that in mind, let's get started!

### Step 0: Set up your environment
#### Step 0.1: PowerShell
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

#### Step 0.2: Build Environment
If you want to build Nova, you're going to have to set up an environment to build Nova in. Luckily for you, this is pretty simple.

I (DethRaid) use MinGW 64 5. We will eventually support Visual Studio 2015, but not yet. So, you'll need to install MinGW 64. If you already have MinGW 64 version 5 or later installed (gcc version 4.9 or later) then you're good to go and you can skip this step.

Installing MinGW 64 is easy: download the installer from [the MinGW SourceForge page](https://sourceforge.net/projects/mingw-w64/). Run the installer, and be sure the select a MinGW version that's version 5 or greater. The other settings, like exception model and thread model, aren't terribly important. I use posix threads and seh exceptions, if you want the same settings. 

After that, we'll have to set your Windows PATH to include MinGW's installation directory. If we don't do that, you won't be able to compile Nova. You're going to have to find the directory where MinGW 64 installed to (it's probably C:\Program Files\mingw-w64), find the `bin` directory in there (you'll have to go down a few levels, but there should only be one folder per level), copy the full path to the `bin` directory (including the `bin` directory) and put that in your PATH. I won't walk you through that, because the steps are longer that I feel like typing, but there's some good instructions [at this link](http://www.computerhope.com/issues/ch000549.htm).

To verify that you set the PATH for MinGW correctly, close PowerShell and re-open it. Closing and re-opening PowerShell makes it read your updated PATH variable. Type in `mingw32-make --help`. You should see a bit of text talking about the command line options for mingw32-make. If it says something like "command not found" then your PATH isn't set correctly (or you didn't re-start PowerShell). Be sure to close PowerShell when you're done.

At this point, you should have a PowerShell that can run scripts, and a MinGW whose commands are accessible from within PowerShell. We're almost ready to set up Nova.

#### 0.3: Install the Java Development Kit
Nova uses Java, so you're going to have to install the Java Development Kit (JDK). If you already have JDK 1.8 installed, you can skip this step.

Go to [the JDK homepage](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and download the latest version of the JDK. Run the installer. It should install itself and set all the proper environment variables. To ensure that it installed correctly, open up a new PowerShell window and type in `java -version`. If it says something like "command not found" then you don't have the JDK properly installed.

#### 0.4: Install Git
If you already have Git installed, you can skip this step.

Go to [the Git website](https://git-scm.com/downloads) and download Git for your system. Run the installer. Be sure to select either "Use Git from the Windows Command Prompt" or "Use Git and optional Unix tools from the Windows Command Prompt".

You can make sure that Git installed correctly by opening up a new PowerShell window and typing in `git --version`. If you see something like "command not found" then you don't have Git properly installed.

#### 0.5: Run Minecraft 1.10
Nova is built off of Minecraft 1.10, so you'll have to run 1.10 at least once. Poke around online for documentation on how to run a specific Minecraft version.

That should be it; your environment is now set up for building Nova. If you follow all these steps and Nova doesn't compile, be sure to let me know. There's a link to our Discord in this project's readme; that's the best place to contact me.

### Step 1: Clone the Git Repo
Open up PowerShell. Navigate to wherever you want to put the Nova development files (anywhere is fine). Type in `git clone https://github.com/NovaMods/nova-renderer.git`. This will download the Nova project files onto your computer. Then, type in `Set-Location nova-renderer`. This will set your current working directory (CWD) to the directory where Nova is.

### Step 2: Set up Nova
From the directory where you downloaded Nova, type `.\nova.ps1 -setup`. This will download and extract MCP, decompile Minecraft 1.10, and move all the MCP files to the correct location. Yay!

Now you'll need to download two libraries. The first, GLM, is easy. You'll want to run these commands:

```Set-Location src\native\src\3rdparty
git clone https://github.com/g-truc/glm.git```

That will install GLM. This is good.

Next, you'll need GLFW. I'm going to type this later, or maybe make CMake do it.

### Step 3: Compile Nova
Open PowerShell and navigate to the directory that you downloaded Nova to in Step 2. Type in `.\nova.ps1 -build`. This will compile Nova. Hopefully it doesn't yell at you too much, but if it does let us know through our Discord server.

### Step 4: Run Nova
Open PowerShell and navigate to the directory that you downloaded Nova to in Step 2. Type in `.\nova.ps1 -run`. This will run Nova, and will probably show you a ton of errors. Maybe it won't, I'm not sure. Either way, please let us know through the Discord so we can fix and problems you might have
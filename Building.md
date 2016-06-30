So, you want to build Nova? AND you want to run it? You're asking for a lot, my friend. Fortunately, I have everything right here on this little card...


1) Install Minecraft. I assume you know how to do that. Be sure you acquire version 1.9. There's a chance Nova will work with other versions, but I make no guarantees.

2) Install MCP. You'll want [this one](http://www.modcoderpack.com/website/content/mcp-924), because it's made for Minecraft 1.9. Then you have to unpack MCP. I forget how exactly to do that, but I think you run the "decompile.bat" script.

3) Download Nova. Open your favorite command-line interface and navigate to your MCP folder. Then, type "git clone https://github.com/NovaMods/nova-renderer.git ." into your terminal. That should clone Nova into the MCP directory. If not, whoops. However you do it, you'll want the root of MCP and the root of Nova to be the same.

4) Apply the patches. They're all in [the patches folder](https://github.com/NovaMods/nova-renderer/tree/master/src/minecraft/patches). The first linein each file tells you the path to the file. Then, there's the line number with what the line should be. Put these lines above whatever line is there now. So if you had

```java
1    void main() {
2       main();
3    }
```

And the patch file said

`2    doStuff();`

The the resulting file should be

```java
1    void main() {
2        doStuff();
3        main();
4    }
```

Work from top to bottom or you'll break it.

4) Build the native code. The native code uses CMake to build. Generate files for your favorite compiler, build it. Woohoo!

Make sure your compiler has full support for C++ 11, and don't use GCC 4.8.3. It doesn't work with json

Right now you need glfw and easylogging++ and [json](https://github.com/nlohmann/json) and probably glm. Put the last three in your compiler's include directory, put glfw somewhere cool

Now you need to tell CMake about glfw. Go to line 5 of [CMakeLists.txt](https://github.com/NovaMods/nova-renderer/blob/master/src/native/src/CMakeLists.txt) and change the first part of that line to the place you put CMake. You might also need to change lines 9 - 11 to point to where you have your C++ #include files, or maybe you can get rid of them because your compiler already knows where its stuff is. Idk.

Once you've done that, you can build Nova. You'll get a `nova-renderer` shared library with your platform's prefixes and file endings and who knows what else.

5) Move it. Make a folder "run" inside your MCP directory and move your nice new shiny shared library to that folder. Don't forget any to include any shared libraries your platform makes the shared library inadvertently depend on!

6) Tell Nova where your shared library is. Go to line 546 in NovaRenderer.java and change it to point to where you put your 'run' folder. 

7) Run MCP! This is the fun bit. Run MCP just like you always would (there's a million tutorials for your IDE). You should see the regular Minecraft window, and a smaller black window. If you're lucky I'll have fixed GUI stuff by the tine you run this and you'll see that. If you're not lucky you'll get a segaulf. Such is life.

Problems? This is super duper early-access pre-alpha pre-release software. It probably runs, but idk. There's a good chance all problems are printed to your console, check that out for errors. You might see things like "can't open a window" or "can't create an OpenGL context". You need a graphics card that supports OpenGL 4.5 to run Nova. I don't know how to fix any other problems, and this software is so early in development I'm still thankful every time it successfully compiles. Did you know Nova is super early in development?
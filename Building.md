So, you want to build Nova? AND you want to run it? You're asking for a lot, my friend. Fortunately, I have everything right here on this little card...


1) Install Minecraft. I assume you know how to do that. Be sure you acquire version 1.9. There's a chance Nova will work with other versions, but I make no garuntees.
2) Install MCP. You'll want [this one](http://www.modcoderpack.com/website/content/mcp-924), because it's made for Minecraft 1.9. Then you have to unpack MCP. I forget how exactly to do that, but I think you run the "decompile.bat" script.
3) Download Nova. Open your favorite command-line interface and navigate to your MCP folder. Then, type "git clone https://github.com/NovaMods/nova-renderer.git ." into your terminal. That should clone Nova into the MCP directory. If not, whoops. However you do it, you'll want the root of MCP and the root of Nova to be the same.
4) Apply the patches. They're all in [the ptches folder](https://github.com/NovaMods/nova-renderer/tree/master/src/minecraft/patches). The first linein each file tells you the path to the file. Then, there's the line number with what the line should be. Put these lines above whatever line is there now. So if you had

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

Right now you need glfw and easylogging++ and [json](https://github.com/nlohmann/json) and probably glm. Put the last three in your compiler's include directory, put glfw somewhere cool

Now you need to tell CMake about glfw. Go to line 5 of [CMakeLists.txt](

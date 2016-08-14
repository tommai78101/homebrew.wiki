# Homebrew

Testing homebrew stuffs.

This project uses Eclipse C/C++ for homebrew application development, and Citra 3DS emulator for homebrew debugging/testing.

### Commit Link

https://github.com/tommai78101/homebrew/tree/99a7b52511d61cbcf88a2c459ab0a7704d62bf41

### Purpose

Display working 3D cube model, with the flexible Console outputs still enabled. Core engine is now running perfectly fine.

### Results

Citra 3DS Qt result:

![](http://i.imgur.com/Ai8Uvxt.png)

### Known Issue

* Do not run with citra.exe (Non-Qt build).

![](http://i.imgur.com/fIGscMk.png)

### Building

Since the Makefile is a bit customized, here is a table for specific `make` commands:

|Make commands|Action|Requirements|
|---|---|---|
|make all|Generates 3DSX and SMDH files.|Requires following [this wiki guide](https://github.com/wedr2/Guide/wiki/Setting-up-3DS-Homebrew-development-environment-using-Eclipse-CDT-for-C-and-CPP).|
|make cia|Generates 3DSX, CIA, and SMDH files.|Requires `makerom`|
|make sideload|Generates 3DSX file, then netloads to your Nintendo 3DS device.|Requires Homebrew Launcher v1.1.0|
|make citra|Generates 3DSX file, then launches the application via Citra emulator.|Requires Citra 3DS emulator. Make sure to change filepath in Makefile.|

***

## Initial Configurations (Optional)

Before we continue with Citro3D programming, we first need to set up the Citra emulator. When you are building your own Citra emulator after cloning from the Citra Github repository and compiling the source codes, you will eventually get two versions of Citra, the Qt and the non-Qt versions, also known as the SDL2 build. I will refer to it as non-Qt, simply because it contains a slight difference in configuration setup than the Qt version. The main differences in both of these versions is the additional graphical user interface that comes with the Qt version and the default settings have hardware renderer enabled, and it is this version that has some particular configurations that we also want for our non-Qt version. We will be changing one setting to the non-Qt version in order to have the same functionalities as with its Qt counterpart.

The first thing you need to do is to locate where your /build/ folder is. This /build/ folder directory is the output folder you use when you're configurating CMake to compile the Citra emulator. If you are not familar with what or where your /build/ folder directory is, please refer back to the [Citra repository](https://github.com/citra-emu/citra), read the Readme.md below, follow the *Building* instructions, and check to see the /build/ folder directory. You may also had renamed the folder directory to something else, so be sure to check other places. If you don't have the /build/ folder, you can try to rebuild the Citra project again, but with the recommended settings in the link above.

Once you have located your /build/ folder directory, look into this folder directory and try to locate where the Citra emulator configuration file is at. Your folder directory is completely different and dependent on what operating systems you are using to build Citra. For example, in the Windows build, the filepath of my folder directory containing the Citra emulator configuration file for the non-Qt version is `sdl2-config.ini`:

`\citra\build\bin\Debug\user\config\sdl2-config.ini`

On a UNIX system, your SDL2 configuration shell script file, should be somewhere here:

`/usr/bin/sdl2-config`

In this configuration file, we need to set a preference variable, `use_hw_renderer`, from `0` to `1`. This enables hardware acceleration, which is what the Citra emulator uses for modern graphics rendering. After setting this variable, from this point on, the non-Qt Citra build will be able to run the application using the hardware renderer. If you can't find it, please let me know of any issues.

Why use the non-Qt Citra emulator build, over the Qt version? There is no significant difference over which build being the better build to launch your game. Both versions can launch your game just fine, but it would be helpful to set the non-Qt build to use the hardware renderer in the first place, before you continue development. I personally use the non-Qt build mainly for screenshots and and whatnots.

Let's move on to the actual Citro3D programming.

## Essential Citro3D Programming

I'm going to skip all the mumble jumbles of graphics programming in general. All you ever need to know about Citro3D are the following:

* Citro3D is a Work-In-Progress 3D graphics library for the Nintendo 3DS family system, utilizing the CTRU library and devkitARM.
* Citro3D is programmed similarly to OpenGL ES 2.0, with vertex and geometry shaders only.
* Citro3D does not have fragment shaders, because the graphics chipset, PICA200, doesn't have them.
* Citro3D goes hand-in-hand with the vertex and geometry shaders, Picasso, which is part of the devkitARM accessories to compile/build shaders for PICA200.
* Picasso is a Graphics Library Shader Language (GLSL) for PICA200, which is the main graphics chipset for the Nintendo 3DS family system.

Moving on, here's the pseudo-code for initializing the Citro3D graphics library:

    1. Initialize 3D.
    2. Initialize Citro3D
    3. Set rendering target.
    4. Set rendering target output.
    5. Create a DVLB shader object.
    6. Create a shader program that uses the DVLB shader object.
    7. Bind the shader program to the graphics card, so the process is now using the shader program.
    8. From the vertex shader, obtain the uniform variables' locations, which will be used for passing in data.
    9. Initialize Attribute Info.
    10. Initialize Buffer Info.
    11. Initialize vertex buffer object data.
    12. Initialize the fragment shading substage. (This is not the fragment shader.)
    13. Initialize lighting.
    14. Setup lighting.
    15. Enter Main Application Loop
    16. Start the Frame Buffer Rendering
    17. Start Scene Rendering.
    18. End the Frame Buffer Rendering.
    19. Repeat from Main Application Loop.
    20. When quitting, release all resources.

See how it is easy to do? Steps 1 ~ 8 must be done in order. You can swap Steps 9 ~ 13 all around in any permutations you want, but it must exist after Step 8, and before Step 15. Step 14 is an extension to Step 13, so it must come after Step 13. Steps 15 ~ 20 must be done in order. Hope it's not confusing.

Now, let's start programming the pseudo-code.

We start off from Version 001 with a bare-boned Core engine. You may have something different, but I will be referring to the engine as the `Core`. 







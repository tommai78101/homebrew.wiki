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


## Notes (by fincs)

    lutInputD0 -> d1
    lutInputD1 -> d3
    lutInputSP -> d0
    lutInputFR -> L*N
    lutInputRB -> d2
    lutInputRG -> d2
    lutInputRR -> d2
    
    Variables:
      - L = Light direction vector = if positional: normalize(light_position - vertex_position); directional: -light_position
      - N = Normal vector
      - V = View vector
      - T = Tangent vector
      - H = Half vector: (L + V) / 2; or rather normalize(L + V)
      - P = Spotlight direction vector
      - φ = "The angle between the projection of H onto the tangent plane and the tangent vector T"
    
    Per-light:
      - lut_SP (Spotlight, S() function)
      - lut_DA (Distance Attenuation)
      - geomFactor0, geomFactor1 (Geometry Factor 0/1 -- either 1 or (L*N) / ( |L+V|^2 ) can be selected)
      - twoSideDiffuse: Whether lighting is clamped for dot product < 0
      - spotEnabled: Whether spotlight is enabled (obviously)
      - distanceAttenuationEnabled: Whether distance attenulation is enabled (obviously)
      - shadowed: Whether a shadow map is being used
    Global:
      - lut_D0
      - lut_D1
      - lut_FR (Fresnel, used for alpha?)
      - lut_RB
      - lut_RG
      - lut_RR
      - lut_input_XX where XX = D0,D1,SP,FR,RB,RG,RA : can select the following values:
        - N·H
        - V·H
        - N·V
        - L·N
        - -L·P (aka "Spotlight" or SP)
        - cos φ (aka CP)
    
    GPU_FRAGMENT_PRIMARY_COLOR:
    For λ = R,G,B:
      - clr = material_emission + material_ambient*scene_ambient
      - for i = 0 to 7
        - tclr = 1
        - if !light_enabled[i]
          - continue
        - lambertian = light_vector * normal_vector
        - if lambertian < 0 && !twoSideDiffuse[i]
          - continue
        - if distanceAttenuationEnabled[i]
          - tclr *= lut_DA[i](distance)
        - if shadowed[i]
          - tclr *= shadow_map_attenuation
        - if spotEnabled[i]
          - tclr *= lut_SP[i](lut_input_SP)
        - tclr *= material_ambient*light_ambient[i] + material_diffuse*light_diffuse[i]*lambertian
        - clr += tclr
    For λ = A:
      - clr = lut_FR(lut_input_FR) ?? <- Not sure.
    
    GPU_FRAGMENT_SECONDARY_COLOR:
    For λ = R,G,B:
      - clr = 0
      - for i = 0 to 7
        - tclr = 1
        - if !light_enabled[i]
          - continue
        - if (light_vector * normal_vector) < 0 && !twoSideDiffuse[i]
          - continue
        - if distanceAttenuationEnabled[i]
          - tclr *= lut_DA[i](distance)
        - if shadowed[i]
          - tclr *= shadow_map_attenuation
        - if spotEnabled[i]
          - tclr *= lut_SP[i](lut_input_SP)
        - tclr *= material_specular0[λ]*light_specular0[i][λ]*lut_D0(lut_input_D0)*geomFactor0
                + material_specular1[λ]*light_specular1[i][λ]*lut_D1(lut_input_D1)*lut_Rλ(lut_input_Rλ)*geomFactor1
        - clr += tclr
    For λ = A:
      - clr = lut_FR(lut_input_FR) ?? <- Not sure.

## Initial Configurations (Optional)

Before we continue with Citro3D programming, we first need to set up the Citra emulator. When you are building your own Citra emulator after cloning from the Citra Github repository and compiling the source codes, you will eventually get two versions of Citra, the Qt and the non-Qt versions, also known as the SDL2 build. I will refer to it as non-Qt, simply because it contains a slight difference in configuration setup than the Qt version. The main differences in both of these versions is the additional graphical user interface that comes with the Qt version and the default settings have hardware renderer enabled, and it is this version that has some particular configurations that we also want for our non-Qt version. We will be changing one setting to the non-Qt version in order to have the same functionalities as with its Qt counterpart.

The first thing you need to do is to locate where your /build/ folder is. This /build/ folder directory is the output folder you use when you're configurating CMake to compile the Citra emulator. If you are not familar with what or where your /build/ folder directory is, please refer back to the [Citra repository](https://github.com/citra-emu/citra), read the Readme.md below, follow the *Building* instructions, and check to see the /build/ folder directory. You may also had renamed the folder directory to something else, so be sure to check other places. If you don't have the /build/ folder, you can try to rebuild the Citra project again, but with the recommended settings in the link above.

Once you have located your /build/ folder directory, look into this folder directory and try to locate where the Citra emulator configuration file is at. Your folder directory is completely different and dependent on what operating systems you are using to build Citra. For example, in the Windows build, the filepath of my folder directory containing the Citra emulator configuration file for the non-Qt version is `sdl2-config.ini`:

`\citra\build\bin\Debug\user\config\sdl2-config.ini`

On a UNIX system, your SDL2 configuration shell script file, should be somewhere here:

`/usr/bin/sdl2-config`

In this configuration file, we need to set a preference variable, `use_hw_renderer`, from `0` to `1`. This enables hardware acceleration, which is what the Citra emulator uses for modern graphics rendering. After setting this variable, from this point on, the non-Qt Citra build will be able to run the application using the hardware renderer. If you can't find it, please let me know of any issues.

Why use the non-Qt Citra emulator build, over the Qt version? There is no significant difference over which build being the better build to launch your game. Both versions can launch your game just fine, but it would be helpful to set the non-Qt build to use the hardware renderer in the first place, before you continue development. I personally use the non-Qt build mainly for screenshots and whatnots.

Let's move on to the actual Citro3D programming.

## Essential Citro3D Programming (Part 1)

I'm going to skip all the mumble jumbles of graphics programming in general. All you ever need to know about Citro3D are the following:

* Citro3D is a Work-In-Progress 3D graphics library for the Nintendo 3DS family system, utilizing the CTRU library and devkitARM, and therefore, there are no documentations or Doxygen available yet.
* Citro3D is programmed similarly to OpenGL ES 2.0, with vertex and geometry shaders only.
* Citro3D does not have fragment shaders, because the graphics chipset, PICA200, doesn't have them.
* Citro3D goes hand-in-hand with the vertex and geometry shaders, Picasso, which is part of the devkitARM accessories to compile/assemble shader bytecodes for PICA200.
* Picasso is a shader assembler program, that assembles `LSL` for PICA200, which is the main graphics chipset for the Nintendo 3DS family system.

P.S. LSL is given by fincs. (Running gag.)

![](https://github.com/tommai78101/homebrew/raw/master/wiki/002-01-lsl.png)

Moving on, here's the pseudo-code for initializing the Citro3D graphics library. Part 1 is Steps 1 ~ 14, Part 2 is Steps 15 ~ 20:

    1. Initialize 3D.
    2. Initialize Citro3D
    3. Set rendering target.
    4. Set rendering target output.
    5. Create a DVLB shader object.
    6. Create a shader program that uses the DVLB shader object.
    7. Bind the shader program to the graphics card, so the process is now using the shader program.
    8. From the vertex shader, obtain the uniform variables' locations, which will be used for passing in data.
    9. Initialize Attribute Info.
    10. Initialize vertex buffer object data.
    11. Initialize Buffer Info.
    12. Initialize the fragment shading substage. (This is not the fragment shader.)
    13. Initialize lighting.
    14. Setup lighting.
    15. Enter Main Application Loop
    16. Start the Frame Buffer Rendering
    17. Start Scene Rendering.
    18. End the Frame Buffer Rendering.
    19. Repeat from Main Application Loop.
    20. When quitting, release all resources.

See how it is easy to do? Steps 1 ~ 8 must be done in order. You can swap Steps 9, 12, and 13 all around in any permutations you want, but it must exist after Step 8, and before Step 15. Steps 10 and 11 must be done in order. Step 14 is an extension to Step 13, so it must come after Step 13. Steps 15 ~ 20 must be done in order. Hope it's not confusing.

Now, let's start programming the pseudo-code.

We start off from Version 001 with a bare-boned Core engine. You may have something different, but I will be referring to the engine as the `Core`. 

    class Core {
    private:
        Output* output;

    public:
        Core(Output* output);
        ~Core();
        void Update(u32 keyDown);
    };

To accomodate Steps 1 ~ 14, we need the `Core` engine to have an `Initialize()` function that is executed upon starting up. As you can imagine, `Initalize()` is quite long, and this is why I broken it up into `Initialize()` and `SceneInitialize()`. You do not have to do it as I do, but please take heed that I did this in my source codes as you're browsing the files around. For this tutorial, I will assume you did not break up `Initialize()`.

Let's add `Initialize()` in the `engine.h`:

    class Core {
    private:
        Output* output;

    public:
        Core(Output* output);
        ~Core();
        void Initialize();
        void Update(u32 keyDown);
    };

And the following `Initialize()` function code in the `engine.cpp` will be explained in chunks, starting from here:

#### Step 1:

    void Core::Initialize(){
        this->output->print("Initializing core.");

It is optional for you to initialize the engine and print out a text message, showing that the engine is being initialized.

        //Enable 3D
        gfxSet3D(true);

[gfxSet3D()](http://smealum.github.io/ctrulib/gfx_8h.html#a7b5743ba9ce490263b12d1575af7ebc1) is used here to enable the 3D stereoscopic effect. This is the 3D slider on your Nintendo 3DS device flipped on. This function is usually called after [gfxInitDefault()](http://smealum.github.io/ctrulib/gfx_8h.html#a236a005ae029247c8bfe4a4a649206fc) is called upon. I enabled this in my source code, is because I want to have 3D stereoscopic effect in my Citro3D application.

#### Step 2:

        //Initializing Citro3D graphics.
        C3D_Init(C3D_DEFAULT_CMDBUF_SIZE);

`C3D_Init()` is used to initialize the Citro3D graphics library, using the default command buffer size. It is in our best interest, for now, that we don't have to know what the default command buffer size is, and what other values we can use beyond this.

#### Step 3:

        //Initializing render targets.
        this->leftTarget = C3D_RenderTargetCreate(240, 400, GPU_RB_RGBA8, GPU_RB_DEPTH24_STENCIL8);
        this->rightTarget = C3D_RenderTargetCreate(240, 400, GPU_RB_RGBA8, GPU_RB_DEPTH24_STENCIL8);

`C3D_RenderTargetCreate()` creates a rendering target using the width (240), height (400), what color format we're using (GPU_RB_RGBA8), and the depth and stencil buffers (GPU_RB_DEPTH24_STENCIL8). Note that the width and height are flipped, because according to CTRU Library, your typical X and Y axis 2D Cartesian coordinate system on the Nintendo 3DS device screen is rotated counterclockwise by 90 degrees. This is a hardware "quirk", and is not something that's determined by Citro3D nor CTRU Library. In short, the screen is 240 pixels wide, and 400 pixels tall.

Because I have enabled 3D stereoscopic effects, I need to render two rendering targets for the left eye and the right eye, which are the `leftTarget` and `rightTarget`, respectively. Now you know why having 3D stereoscopic effects is taxing on your game, because your Nintendo 3DS device is rendering the screen twice, when enabled.

        //Clearing render targets;
        C3D_RenderTargetSetClear(this->leftTarget, C3D_CLEAR_ALL, COMMON_CLEAR_COLOR, 0);
        C3D_RenderTargetSetClear(this->rightTarget, C3D_CLEAR_ALL, COMMON_CLEAR_COLOR, 0);

After creating both rendering targets (or one target, if you choose not to enable 3D stereoscopic effects), we have to clear the rendering targets fully (C3D_CLEAR_ALL) using a color that represents the targets being cleared of everything (COMMON_CLEAR_COLOR). This COMMON_CLEAR_COLOR is a custom defined value of hexidecimal RGBA value, 0x68B0D8FF, or Cornflower Blue, the default color used in XNA 2.0. You can replace the COMMON_CLEAR_COLOR with any hexidecimal RGBA value in the format, RRGGBBAA. We ignore the last parameter, which is the Depth Buffer Clear Color. This is set to 0, or Black, probably to remove any traces of depth buffer data remaining on the screen, as the rendering targets are updated.

#### Step 4:

        //Setting render outputs.
        C3D_RenderTargetSetOutput(this->leftTarget, GFX_TOP, GFX_LEFT, COMMON_DISPLAY_TRANSFER_FLAGS);
        C3D_RenderTargetSetOutput(this->rightTarget, GFX_TOP, GFX_RIGHT, COMMON_DISPLAY_TRANSFER_FLAGS);

`C3D_RenderTargetSetOutput()` is used to set the rendering targets to output to the screen. We set both the `leftTarget` and the `rightTarget` to the left and right stereoscopic eye screen with the COMMON_DISPLAY_TRANSFER_FLAGS set. If you're using one rendering target, by default, it should be set to output to the screen with the GFX_LEFT, or the left stereoscopic eye screen. The COMMON_DISPLAY_TRANSFER_FLAGS is as follows:

* [GX_TRANSFER_FLIP_VERT(0)](http://smealum.github.io/ctrulib/gx_8h.html#a19b4c4ad91299256a7c285e9ba7673b9) - Creates a transfer vertical flip flag. We disable this for now.
* [GX_TRANSFER_OUT_TILED(0)](http://smealum.github.io/ctrulib/gx_8h.html#af921823b2f2e0cfcd521bea00a2b07b5) - Creates a transfer tiled output flag. We disable this for now.
* [GX_TRANSFER_RAW_COPY(0)](http://smealum.github.io/ctrulib/gx_8h.html#a8a13b70de5fd2429358b11e384f94964) - Creates a transfer raw copy flag. We disable this for now.
* [GX_TRANSFER_IN_FORMAT(GX_TRANSFER_FMT_RGBA8)](http://smealum.github.io/ctrulib/gx_8h.html#ae325a34e9b8fb5288de35ee469dfe214) - Creates a transfer input format flag. We set the flag to use GX_TRANSFER_FMT_RGBA8.
* [GX_TRANSFER_OUT_FORMAT(GX_TRANSFER_FMT_RGBA8)](http://smealum.github.io/ctrulib/gx_8h.html#ab80b0d3eac6026af376128823e1ef8b6) - Creates a transfer output format flag. We set the flag to use GX_TRANSFER_FMT_RGBA8.
* [GX_TRANSFER_SCALING(GX_TRANSFER_SCALE_NO)](http://smealum.github.io/ctrulib/gx_8h.html#aaa2327272dfcbc724f4c1d09aa60cd45) - Creates a transfer scaling flag. We set the flag to not use any anti-aliasing modes.


         this->SceneInitialize();



After all of the above, we move on to the scene initialization codes, Steps 5 ~ Steps 14. As mentioned before, you may choose to separate the codes up here, or continue inside the `Initialize()` function.

#### Step 5:

    void Core::SceneInitialize(){
    	this->output->print("Initializing scene.");

As with `Initialize()`, you may optionally choose to print out a text message showing the scene is being initialized.
    	
    	//Load vertex shader, then create a shader program to bind the vertex shader to.
    	//The variables are automatically generated from PICA shader files when using "make" commands.
    	this->vertexShader_dvlb = DVLB_ParseFile((u32*) vshader_shbin, vshader_shbin_size);

We first need to create a DVLB shader object. (DVLB has no meaning other than its identifier, but I'm personally calling it D.M.P. VectorGraphics Language Bytecode.) This `DVLB_s` object is obtained by parsing the `vshader_shbin` with the given `vshader_shbin_size`. Both of these variables are only generated at compile-time, meaning you may not be able to see where exactly are the variables at. To avoid compilation errors, let's make sure we have `#include "vshader_shbin.h"` set in our `common.h`.

#### Step 6:

    	shaderProgramInit(&this->program);
    	shaderProgramSetVsh(&this->program, &this->vertexShader_dvlb->DVLE[0]);

After parsing the `DVLB_s` shader object, We can then create a shader program, with the handle `program`, and initialize the `program`. After that, we set the vertex shader with `shaderProgramSetVsh()` to have the `program` point towards the `DVLB_s` object's `DVLE` array. (Again, no meaning other than its identifier. I personally called it D.M.P. VectorGraphics Language Elements.) For now, this is the default method of setting up the shader program.

#### Step 7:
    	
    	//Binding.
    	C3D_BindProgram(&this->program);
    	
We then bind the shader program. The homebrew application is now using the shader program.

#### Step 8:

    	//Get location of uniforms used in the vertex shader.
    	this->uLoc_projection = shaderInstanceGetUniformLocation(this->program.vertexShader, "projection");
    	this->uLoc_modelView = shaderInstanceGetUniformLocation(this->program.vertexShader, "modelView");
    	
With the shader program bound to our homebrew application, we can then go ahead and fetch the locations of the uniforms, `modelView` and `projection`. Uniforms are a global shader language variable declared with the "uniform" storage qualifier. These act as parameters that the user of a shader program can pass to that program. They are named as such because they do not change from one execution of a shader program to the next within a particular rendering call.

These locations are later used in passing in data back into the uniforms when we are scene rendering game objects on the screen.

#### Step 9:

    	//Initialize attributes, and then configure them for use with vertex shader.
    	C3D_AttrInfo* attributeInfo = C3D_GetAttrInfo();
    	AttrInfo_Init(attributeInfo);
    	AttrInfo_AddLoader(attributeInfo, 0, GPU_FLOAT, 3); //First float array = vertex position.
    	AttrInfo_AddLoader(attributeInfo, 1, GPU_FLOAT, 2); //Second float array = texture coordinates.
    	AttrInfo_AddLoader(attributeInfo, 2, GPU_FLOAT, 3); //Third float array = normals.

We initialize the `C3D_AttrInfo` Attribute Info object here, and then add loaders to the object to load data in. As you can see, we are loading up 3 things, a vertex position of size 3 floating numbers (X, Y, and Z), a texture coordinate of size 2 floating numbers (X, and Y), and the vertex normal of size 3 floating numbers (X, Y, and Z). They are defined in the `common.h` as the following:

    typedef struct {
    	float positions[3];
    	float texcoords[2];
    	float normals[3];
    } Vertex;

With starting from the top to bottom, they are ordered as ID #0, #1, and #2. The ID numbers are determined by the positions of the primitive data types in the `Vertex` struct. For example, `positions` is the first array data structure in the `Vertex` struct, therefore it will be read in first by the Attribute Info. And as such, we designate the ID number, #0, or `0` in the first `AttrInfo_AddLoader()`. And so on for the other `AttrInfo_AddLoader()` functions. The ID values are crucial in the Step 11.

#### Step 10:
    	
After adding the loaders to the `C3D_AttrInfo` object, we need to first create the vertex buffer objects. Before we do that, we need to define a list of `Vertex` structs. Here in the `common.h`, I used a list of `Vertex` structs, constructed to resemble a cube with the normals facing outwards, and the texture coordinates set to fit in the size of each side. This list is placed in the `common.h` as follows:

    static const Vertex vertexList[] =
    {
    	// First face (PZ)
    	// First triangle
    	{ {-0.5f, -0.5f, +0.5f}, {0.0f, 0.0f}, {0.0f, 0.0f, +1.0f} },
    	{ {+0.5f, -0.5f, +0.5f}, {1.0f, 0.0f}, {0.0f, 0.0f, +1.0f} },
    	{ {+0.5f, +0.5f, +0.5f}, {1.0f, 1.0f}, {0.0f, 0.0f, +1.0f} },
    	// Second triangle
    	{ {+0.5f, +0.5f, +0.5f}, {1.0f, 1.0f}, {0.0f, 0.0f, +1.0f} },
    	{ {-0.5f, +0.5f, +0.5f}, {0.0f, 1.0f}, {0.0f, 0.0f, +1.0f} },
    	{ {-0.5f, -0.5f, +0.5f}, {0.0f, 0.0f}, {0.0f, 0.0f, +1.0f} },
    
    	// Second face (MZ)
    	// First triangle
    	{ {-0.5f, -0.5f, -0.5f}, {0.0f, 0.0f}, {0.0f, 0.0f, -1.0f} },
    	{ {-0.5f, +0.5f, -0.5f}, {1.0f, 0.0f}, {0.0f, 0.0f, -1.0f} },
    	{ {+0.5f, +0.5f, -0.5f}, {1.0f, 1.0f}, {0.0f, 0.0f, -1.0f} },
    	// Second triangle
    	{ {+0.5f, +0.5f, -0.5f}, {1.0f, 1.0f}, {0.0f, 0.0f, -1.0f} },
    	{ {+0.5f, -0.5f, -0.5f}, {0.0f, 1.0f}, {0.0f, 0.0f, -1.0f} },
    	{ {-0.5f, -0.5f, -0.5f}, {0.0f, 0.0f}, {0.0f, 0.0f, -1.0f} },
    
    	// Third face (PX)
    	// First triangle
    	{ {+0.5f, -0.5f, -0.5f}, {0.0f, 0.0f}, {+1.0f, 0.0f, 0.0f} },
    	{ {+0.5f, +0.5f, -0.5f}, {1.0f, 0.0f}, {+1.0f, 0.0f, 0.0f} },
    	{ {+0.5f, +0.5f, +0.5f}, {1.0f, 1.0f}, {+1.0f, 0.0f, 0.0f} },
    	// Second triangle
    	{ {+0.5f, +0.5f, +0.5f}, {1.0f, 1.0f}, {+1.0f, 0.0f, 0.0f} },
    	{ {+0.5f, -0.5f, +0.5f}, {0.0f, 1.0f}, {+1.0f, 0.0f, 0.0f} },
    	{ {+0.5f, -0.5f, -0.5f}, {0.0f, 0.0f}, {+1.0f, 0.0f, 0.0f} },
    
    	// Fourth face (MX)
    	// First triangle
    	{ {-0.5f, -0.5f, -0.5f}, {0.0f, 0.0f}, {-1.0f, 0.0f, 0.0f} },
    	{ {-0.5f, -0.5f, +0.5f}, {1.0f, 0.0f}, {-1.0f, 0.0f, 0.0f} },
    	{ {-0.5f, +0.5f, +0.5f}, {1.0f, 1.0f}, {-1.0f, 0.0f, 0.0f} },
    	// Second triangle
    	{ {-0.5f, +0.5f, +0.5f}, {1.0f, 1.0f}, {-1.0f, 0.0f, 0.0f} },
    	{ {-0.5f, +0.5f, -0.5f}, {0.0f, 1.0f}, {-1.0f, 0.0f, 0.0f} },
    	{ {-0.5f, -0.5f, -0.5f}, {0.0f, 0.0f}, {-1.0f, 0.0f, 0.0f} },
    
    	// Fifth face (PY)
    	// First triangle
    	{ {-0.5f, +0.5f, -0.5f}, {0.0f, 0.0f}, {0.0f, +1.0f, 0.0f} },
    	{ {-0.5f, +0.5f, +0.5f}, {1.0f, 0.0f}, {0.0f, +1.0f, 0.0f} },
    	{ {+0.5f, +0.5f, +0.5f}, {1.0f, 1.0f}, {0.0f, +1.0f, 0.0f} },
    	// Second triangle
    	{ {+0.5f, +0.5f, +0.5f}, {1.0f, 1.0f}, {0.0f, +1.0f, 0.0f} },
    	{ {+0.5f, +0.5f, -0.5f}, {0.0f, 1.0f}, {0.0f, +1.0f, 0.0f} },
    	{ {-0.5f, +0.5f, -0.5f}, {0.0f, 0.0f}, {0.0f, +1.0f, 0.0f} },
    
    	// Sixth face (MY)
    	// First triangle
    	{ {-0.5f, -0.5f, -0.5f}, {0.0f, 0.0f}, {0.0f, -1.0f, 0.0f} },
    	{ {+0.5f, -0.5f, -0.5f}, {1.0f, 0.0f}, {0.0f, -1.0f, 0.0f} },
    	{ {+0.5f, -0.5f, +0.5f}, {1.0f, 1.0f}, {0.0f, -1.0f, 0.0f} },
    	// Second triangle
    	{ {+0.5f, -0.5f, +0.5f}, {1.0f, 1.0f}, {0.0f, -1.0f, 0.0f} },
    	{ {-0.5f, -0.5f, +0.5f}, {0.0f, 1.0f}, {0.0f, -1.0f, 0.0f} },
    	{ {-0.5f, -0.5f, -0.5f}, {0.0f, 0.0f}, {0.0f, -1.0f, 0.0f} },
    };

With the list of `Vertex` structs set, we can continue with creating the vertex buffer objects. 

    	//Create vertex buffer objects.
    	this->vbo_data = linearAlloc(sizeof(vertexList));
    	std::memcpy(this->vbo_data, vertexList, sizeof(vertexList));

We allocate the size of the vertex list, `vertexList` with [linearAlloc()](http://smealum.github.io/ctrulib/linear_8h.html#a73a6bd0b398a08f695e16e07267a7424). Then we copy all of the data from `vertexList` over to the allocated memory chunk with the size of `vertexList`. 

#### Step 11:

    	//Initialize and configure buffers.
    	C3D_BufInfo* bufferInfo = C3D_GetBufInfo();
    	BufInfo_Init(bufferInfo);
    	BufInfo_Add(bufferInfo, this->vbo_data, sizeof(Vertex), 3, 0x210);

With both our vertex buffer objects set, and the `C3D_AttrInfo` object initialized, we then initialize and configure our `C3D_BufInfo` Buffer Info object. We first need to obtain the `C3D_BufInfo` object by using `C3D_GetBufInfo()`. Then we initialize it with `BufInfo_Init()`. And finally, we add the vertex buffer objects, the size of each vertex buffer object which is the size of a `Vertex` struct, the number of `C3D_AttrInfo` data it needs to load, and the ID values via `BufInfo_Add()`. The ID values need to be listed as a `u32` number in hexidecimal value, starting from the last loaded data to the first loaded data.

For example, we have 3 data loaded by the `C3D_AttrInfo` object to our `C3D_BufInfo` object. It first starts with the **least significant digit** to the **most significant digit**, starting with 0 in 0x210, and loads the data according to the ID value, #0, the `C3D_AttrInfo` has. Then it increases the digit mask, which is now 1 in 0x210, and loads the data according to the new ID value, #1. And this goes on, until it reaches 2 in 0x210, for ID value #2. 

If you have 4 data needed to be loaded, you pass in the number of data for loading to `BufInfo_Add()`, and the value as 0x3210. 5 data? 0x43210. And so on.

#### Step 12: 	
    	
    	// Configure the first fragment shading substage to blend the fragment primary color
    	// with the fragment secondary color.
    	// See https://www.opengl.org/sdk/docs/man2/xhtml/glTexEnv.xml for more insight
    	C3D_TexEnv* environment = C3D_GetTexEnv(0);
    	C3D_TexEnvSrc(environment, C3D_Both, GPU_FRAGMENT_PRIMARY_COLOR, GPU_FRAGMENT_SECONDARY_COLOR, 0);
    	C3D_TexEnvOp(environment, C3D_Both, 0, 0, 0);
    	C3D_TexEnvFunc(environment, C3D_Both, GPU_ADD);

Since there is no fragment shader support on the PICA200 graphics chipset, both the actual Nintendo 3DS family devices and the Citra emulator uses a different way of creating texture combiners in the fragment shading substage. The first thing we need to do is to initialize our environment with `C3D_GetTexEnv()`. 

Next, we create the texture combiner source parameter from the 3 given sources, GPU_FRAGMENT_PRIMARY_COLOR, GPU_FRAGMENT_SECONDARY_COLOR, and GPU_PRIMARY_COLOR (value is 0), and set the same texture combiner to the environment's source RGB and Alpha channels with `C3D_Both`, using `C3D_TexEnvSrc()`.

Then, we create the texture combiner operand parameter from the 3 operands, which we all set to GPU_TEVOP_RGB_SRC_COLOR (value is 0), and set the environment's operand RGB and Alpha channels with `C3D_Both`, using `C3D_TexEnvOp()`.

Finally, we set the texture function to GPU_ADD for the environment's RGB and Alpha channels.

More information can be found at [CTRU Library Documentation](http://smealum.github.io/ctrulib/enums_8h.html) and [Khronos Group OpenGL ES 1.1 specification](https://www.khronos.org/opengles/sdk/1.1/docs/man/glTexEnv.xml).

#### Step 13:
    	
Before we continue, we need to create a lighting properties for our Cube object. This lighting properties is applied to the entire lighting environment, so the lighting will reflect light based on the lighting properties when reflected from our Cube game object.

The lighting properties, also known as the Material or `C3D_Material` object, is placed in the `common.h` as follows:

    static const C3D_Material material =
    {
    	{ 0.2f, 0.2f, 0.2f }, //ambient
    	{ 0.4f, 0.4f, 0.4f }, //diffuse
    	{ 0.8f, 0.8f, 0.8f }, //specular0
    	{ 0.0f, 0.0f, 0.0f }, //specular1
    	{ 0.0f, 0.0f, 0.0f }, //emission
    };

For more information about what the values stand for, see [here](http://pyopengl.sourceforge.net/context/tutorials/shader_5.html).

With the `C3D_Material` set, we can then work with the lighting environment, or the general lighting in our scene.

    	//Lighting setup
    	C3D_LightEnvInit(&this->lightEnvironment);
    	C3D_LightEnvBind(&this->lightEnvironment);
    	C3D_LightEnvMaterial(&this->lightEnvironment, &material);

We initialize the lighting by creating a lighting environment using `C3D_LightEnvInit()`, and binding the lighting environment to our homebrew application using `C3D_LightEnvBind()`. Then, we pass in our `C3D_Material` object to our lighting environment via `C3D_LightEnvMaterial()`.

This means the shader program will be able to calculate the lighting based on the given `C3D_Material` properties.
    	
    	LightLut_Phong(&this->lut_Phong, 30);
    	C3D_LightEnvLut(&this->lightEnvironment, GPU_LUT_D0, GPU_LUTINPUT_LN, false, &this->lut_Phong);

We use the [Phong reflection model](https://en.wikipedia.org/wiki/Phong_reflection_model) with the shininess level set to 30, and apply the Phong lighting illumination to the lighting environment, with D0 look-up texture (GPU_LUT_D0) and using Look-up Texture Input, GPU_LUTINPUT_LN, (LightVector * Normal) with signed results (false).

#### Step 14:
    	
    	C3D_FVec lightVector = {{ 16.0, 0.5, 0.0, 0.0 }};
    	C3D_LightInit(&this->light, &this->lightEnvironment);
    	C3D_LightColor(&this->light, 1.0, 1.0, 1.0);
    	C3D_LightPosition(&this->light, &lightVector);
    }

We set the source light position in world space with the given vector. For vectors, always remember if the last value, the W component, is `0.0f`, it is a direction/orientation vector. If it is `1.0f`, it is a position vector. However, we are only concerned with the X, Y, and Z components.

We use the lighting environment shading model to initialize the light in the scene via `C3D_LightInit()`, and set the lighting color to bright white (normalized RGB values set 1.0f) via `C3D_LightColor()`, and placed the lighting position at `lightVector` position in world space via `C3D_LightPosition()`.


Whew! That's a lot to digest for initializing Citro3D, but these 14 Steps so far is very important for setting your scenes up with the right properties.

## Essential Citro3D Programming (Part 2)

#### Step 15 and 19:

With all of the Citro3D initialization process out of the way, it's time for us to move on to the `main()` code. In Steps 15 ~ 20, it is all about updating the engine and rendering objects to the screen. We update the homebrew application's logic and rules, and we draw the things we want to present to the user on the screen after the update has happened.

In our feedback loop, or known as the "main loop", we are polling for user inputs, then updating the new inputs, and finally rendering things to the screen. That's 3 things in total that we are doing in the main loop per loop iteration. In pseudo-code, the main loop looks like this:

    while (aptMainLoop()){
    	HandleInput
    	Update
    	Render
    }

Handling inputs need to be at the top of the loop, in order to pass in the updated values down for Updating so the Rendering can then draw the current state that was "just" updated before. Here's the actual code of the `while` pseudo-code, taken from the `main.cpp`:

    	while (aptMainLoop()){
    		hidScanInput();
    		u32 downEvent = hidKeysDown();
    		u32 heldEvent = hidKeysHeld();
    		if ((downEvent & KEY_START) || (heldEvent & KEY_START)){
    			break;
    		}
    		else if ((downEvent & KEY_A) || (heldEvent & KEY_A)){
    			count++;
    			std::stringstream s;
    			s << "Hello world. Count: " << count;
    			output.print(s.str());
    		}
    		else if (downEvent & KEY_B){;
    			output.setReverseFlag(!output.getReverseFlag());
    			std::stringstream s;
    			s << "Reversing output direction to " << (output.getReverseFlag() == 1 ? "TRUE" : "FALSE") << ".";
    			output.print(s.str());
    			output.printAll();
    		}
    		
    		core.Update(downEvent);
    		core.Render();
    	}

Whenever the user presses down on the A button, we process the input, and handle it by printing out "Hello world.", followed by the total number of A presses. If the user presses the B button, we handle it setting the reverse flag with the opposite output. If no other input events are polled, we then continue on to updating the `Core` engine, and then rendering the new information we have gathered.

Note in here, I did not directly print out the values, and resorted to using `std::stringstream` to control where the text cursor is going to go. This is to avoid the text output issue that plagued in the CTRU Library before it is fixed, mentioned in the previous tutorial. You don't need to do what I did for later versions.

With the main loop set in stone, we move on to work on the `Core` engine rendering. We do not focus on `Core` engine updates at this time.

#### Step 16:

If we are to display objects to our screen, we need to initiate rendering to our render targets. We have two render targets, for the left eye and the right eye, that are available when we initialize them. I'm assuming you have two render targets, and the following section shows how to handle 3D stereoscopic effects by using the two render targets. If you are using only one render target, you may wish to skip ahead.

The first thing we need to do is to fetch the intensity of the 3D stereoscopic effect, which is determined by how far up the 3D Slider is on your Nintendo 3DS handheld. This value can be obtained via [osGet3DSliderState()](https://smealum.github.io/ctrulib/os_8h.html#a3b62a51a9c8f111843c1fd3ef0756026), from `3ds.h`. I do not believed the Citra emulator is able to display 3D stereoscopic effects, but if it is emulated at some point, this passage will be modified to reflect upon the change.

Once we obtain the intensity value of the 3D stereoscopic effect, we need to divide it by the maximum intensity, `3.0f`. Reason for dividing by `3.0f` is "to reduce the effects down to a third."

![](https://github.com/tommai78101/homebrew/raw/master/wiki/002-02-iod.png)

The code for 3D stereoscopic effects is done as follows:

    void Core::Render() {
    	float slider = osGet3DSliderState();
    	
    	//Inter Ocular Distance
    	float iod = slider / 3.0f;
    	
    	//Rendering scene
    	C3D_FrameBegin(C3D_FRAME_SYNCDRAW);
    	{
    		C3D_FrameDrawOn(this->leftTarget);
    		this->SceneRender(-iod);
    		if (iod > 0.0f){
    			C3D_FrameDrawOn(this->rightTarget);
    			this->SceneRender(iod);
    		}
    	}
    	C3D_FrameEnd(0);
    }

`C3D_FrameBegin()` is where we start our draw calls in, using the mode `C3D_FRAME_SYNCDRAW`, which tells Citro3D not to render the frame until the previous frame has finished rendering. `C3D_FrameEnd()` is where we stop our draw calls, and passing `0` in to say we don't have any flags to set. `C3D_FrameDrawOn()` is where we prepare the render targets. This needs to be called before we actually start drawing, which is done in `SceneRender()` that is coming up next. Otherwise, we don't have any targets (or anything) to draw to.

If the `iod` value is non-zero (meaning the 3D stereoscopic effects are enabled), then we draw the other render target. And since the `iod` value is definitely non-zero at this point, we pass in a negative `iod` to the left eye and positive `iod` to the right eye, to compensate the offsets on the X axis, aligning parallel with our eyes from the origin center point between the eyes (a.k.a., the center point in between your eyebrows is the origin center point).

#### Step 17:

This is the code for `SceneRender()`:

    	void Core::SceneRender(float interOcularDistance){
    		//Compute projection matrix.
    		Mtx_PerspStereoTilt(&this->projectionMatrix, 40.0f * (std::acos(-1) / 180.0f), 400.0f / 240.0f, 0.01f, 1000.0f, interOcularDistance, 2.0f);
    		Mtx_Translate(&this->projectionMatrix, 0.0, 0.0, -10.0 + this->distZ);
    		
    		//Calculate model view matrix.
    		C3D_Mtx modelView;
    		Mtx_Identity(&modelView);
    		Mtx_Translate(&modelView, 0.0, 0.0, -2.0 + sinf(this->angleX));
    		Mtx_RotateX(&modelView, this->angleX, true);
    		Mtx_RotateY(&modelView, this->angleY, true);
    		
    		if (interOcularDistance >= 0.0f){
    			this->angleX += radian;
    			this->angleY += radian;
    		}
    		
    		//Update uniforms
    		C3D_FVUnifMtx4x4(GPU_VERTEX_SHADER, this->uLoc_projection, &this->projectionMatrix);
    		C3D_FVUnifMtx4x4(GPU_VERTEX_SHADER, this->uLoc_modelView, &modelView);
    		
    		//Draw the vertex buffer objects.
    		C3D_DrawArrays(GPU_TRIANGLES, 0, vertexListSize);
    	}

All of the matrix mathematics you have learned in your linear algebra courses will apply here. I put all of the matrix math logic in this function, so it is easier to manage.

To begin, we need to set the following variables:

* Projection Matrix: This matrix is used to convert world space to view space.
* View Matrix: This matrix is used to convert model space to world space.
* Model Matrix: This matrix is used to transform the model by its position, its rotation, and its scale.

I combined the model and view matrices together to form ModelView Matrix. This matrix is used when we are only moving the world around with the camera staying put.

`Mtx_PerspStereoTilt()` is used to generate a perspective projection matrix, with 3D stereoscopic effects support, rotated (tilt) by 90 degrees counterclockwise on the Z axis. This tilt is used due to the Nintendo 3DS screen orientation. If you don't want to use tilt, use `Mtx_PerspStereo()`. For those using one render target, you can use the equivalent, `Mtx_Persp()` instead. If you wished to use an orthographic projection matrix, you can use `Mtx_OrthoTilt()`, or `Mtx_Ortho()` without the tilt. For more information, you can look [here](https://github.com/fincs/citro3d/tree/master/source/maths) for a list of useful matrix functions.

Here, I used `Mtx_Translate()` and translate the perspective projection matrix backwards/behind by 10 units, so I can see objects near the world origin.

We initialize the ModelView Matrix using `Mtx_Identity()` after declaring the `C3D_Mtx` matrix object, then calculate the ModelView matrix and have the cube object wobbling around, while rotating on the X and Y axis, using `Mtx_RotateX()` and `Mtx_RotateY()`.

We checked to see if the Inter-Ocular Distance is positively non-zero. If true, we add an extra radian to both the pitch (`angleX`) and yaw (`angleY`). This is done so the left eye and the right eye will see slightly different views of the same object, creating the 3D effect, and is why we pass in a negative and positive `iod` to the left and right eye `SceneRender()`.

Next, we update the matrix uniforms used in our vertex shader program. This is where the location of the uniforms are used, as mentioned earlier. Since our matrices are of size 4x4, we use `C3D_FVUnifMtx4x4()` to update.

And finally, we call upon our draw call, `C3D_DrawArrays()`. This must be called after `C3D_FrameDrawOn()` that was mentioned earlier.

Now, our application can now draw objects to the screen!

#### Step 20:

After the user wishes to quit the application, we need to handle resource deallocation and uninitialization. Go ahead and add `SceneExit()` to our `Core` class object. This is how it looks in my `core.h`:

    class Core {
    private:
    	//Some other variables...
    	
    	//Functions
    	void Initialize();
    	void SceneInitialize();
    	void SceneRender(float interOcularDistance);
    	void SceneExit();
    	
    public:
    	Core(Output* output);
    	~Core();
    	void Update(u32 keyDown);
    	void Render();
    };

And this is the `SceneExit()` code:

    void Core::SceneExit(){
    	this->output->print("Exiting scene.");
    	
    	//Free vertex buffer object.
    	linearFree(this->vbo_data);
    	
    	//Free shader program
    	shaderProgramFree(&this->program);
    	DVLB_Free(this->vertexShader_dvlb);
    }

For our vertex buffer object data, we used `linearAlloc()` to allocate memory for us to store the vertex data. Now, we want to free the resource up. We use `linearFree()` to handle this.

We also have a shader program and the `DVLB_s` object that we created when initializing our homebrew application. We free them using `shaderProgramFree()` and `DVLB_Free()`, respectively.

`SceneExit()` should be placed just before `gfxExit()` is called outside of our main loop, so the resources all fully freed up before our graphics chipset handle is de-initialized.

And that is all for Version 002. You have successfully shown off an object in an empty world, on your screen, with 3D stereoscopic effects. Try it out and see what you can do with it.

See you for the next lesson!
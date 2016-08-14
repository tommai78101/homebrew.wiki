# Homebrew

Testing homebrew stuffs.

This project uses Eclipse C/C++ for homebrew application development, and Citra 3DS emulator for homebrew debugging/testing.

### Commit Link

https://github.com/tommai78101/homebrew/tree/3558d1d3ecf8aacb301941e76e5ff9596c4f0fe3

### Purpose

Get the Console to be functional in 2 orientations, forward and reverse.

### Building

Since the Makefile is a bit customized, here is a table for specific `make` commands:

|Make commands|Action|
|---|---|
|make all|Generates 3DSX and SMDH files.|
|make cia|Generates 3DSX, CIA, and SMDH files. (You require `makerom`)|
|make sideload|Generates 3DSX file, then netload to your Nintendo 3DS device. (You require Homebrew Launcher v1.1.0)|
|make citra|Generates 3DSX file, then launches the application via Citra emulator (Make sure to change filepath in Makefile.)|


### Results

Forward Orientation:

![](http://i.imgur.com/gz15sh3.png)

Reverse Orientation:

![](http://i.imgur.com/10rw5QP.png)


***

## Jumping the Wagon!

In this very first lesson of the Citro3D programming tutorial, we want to use a nice little foundation for a small homebrew application. This foundation will mark my personal preferences, as well as the coding styles and direction that this project will be going for. This entire project will be using C++, with a mix of C in some cases.

Before we continue, let's talk about how the Console Output behaves.

When we think about the Console, we should be not be thinking about some video game console, but rather about a Debug Log Output Console, which is used to print text onto the screen. It makes sense to have it keeps track of what text messages that are outputted to the screen. Let's start by creating a class object, the `Output` class in the `output.h`, that is able to print text out, and keeps track of the output messages.

    class Output {
    private:
    	std::vector<std::string> messageLog;
    	
    public:
    	Output();
    	~Output();
    };

Going from top to bottom, we have a vector container, messageLog, that stores string values. The vector container is useful in that it can increase/decrease the list array size dynamically at run-time. We would no longer have to worry about fixed-size arrays and having to implementing the hassle of copying arrays. We also specified the constructor and destructor, but we don't have a use case yet. It is recommended to type out the constructor and destructor for completeness and a reminder, telling you what you need to do to handle the data when it's initialized and uninitialized.

Let's go ahead and implement a `print()` function for the Output class, so we have some actions that we can call upon. This function takes in a string value, and returns nothing, since it is mostly a pure action call.

    class Output {
    private:
    	std::vector<std::string> messageLog;
    	
    public:
    	void print(const std::string& message);
    	Output();
    	~Output();
    };

And here's the definitions for all functions we have in the Output class thus far:

    Output::Output() {
    }
    
    Output::~Output() {
    }
    
    void Output::print(const std::string& message){
    	this->messageLog.push_back(message);
    	if (this->messageLog.size() > 29){
    		this->messageLog.erase(this->messageLog.begin());
    	}
    }

We first push the text message we pass in, as we call upon the function, into the vector container. Then, once the size of the vector container exceeds a certain amount of messages (here, the threshold is 29 units because of the constraints in space size.)

Going forward, we now have a pretty basic Output class. We can then move on to creating our main code application to run and use our Output class. Our code will then tie in the essential features we need to use in order to run it on Citra emulator.

First, let's set up the header files. I used a root header structure, where the source files are only associated with their header files. It's very similar to [this](http://stackoverflow.com/questions/27308772/single-header-file-with-all-the-necessary-include-statements), where in the root of all things, we have a common, broad header file that we can all refer from our smaller, specific header files.

Crappy graph as follows, showing how my header files are structured:

![](https://github.com/tommai78101/homebrew/raw/master/wiki/001-01-header.png)
Subsequent tutorial articles will refer to this type of header structure, since that's how my code is written in the first place. You can look up the source code from the Commit Link at the top of this wiki article, if you don't know how it is written. Moving on to the source code!

     int main() {
     	gfxInitDefault();
     	gfxExit();
     	return 0;
     }

That's very essential, isn't it? We first need to initialize the graphics using the default configurations, which is provided by the CTR Utility library (known as libctru, or ctrulib). After we have initialized the frame buffers with [[gfxInitDefault()](http://smealum.github.io/ctrulib/gfx_8h.html#a236a005ae029247c8bfe4a4a649206fc)], we then need to call on its counterpart, [[gfxExit()](http://smealum.github.io/ctrulib/gfx_8h.html#aa446ccfdfdd4c575e648956ae96f2a3b)], called to uninitialize the graphics, before exiting the application. The links provided will link you to the sections in the CTRU library documentation explaining what it does. Remember to browse around there for other useful functions you may use in the future.

After doing this, we need to obtain the actual Console object, [PrintConsole](http://smealum.github.io/ctrulib/structPrintConsole.html). 

    int main() {
    	gfxInitDefault();
    	PrintConsole bottomScreen;
    	consoleSelect(consoleInit(GFX_BOTTOM, &bottomScreen));
    	gfxExit();
    	return 0;
    }

We first declare a `PrintConsole` object. I'm using the bottom screen as the main output screen, because we will later be using more interesting things for the top screen. We then pass in a reference to the `PrintConsole` object, and marking it as `GFX_BOTTOM` to the [consoleInit()](http://smealum.github.io/ctrulib/console_8h.html#a8e014e84f81ff901ca62d7669a8c8de8). This function returns a pointer to the initialized `PrintConsole` object, so we continue to pass the same pointer to [consoleSelect()](http://smealum.github.io/ctrulib/console_8h.html#ac2f9e3b09fe2b65e02598ed556d9e10f) to select the `PrintConsole` for active message printing. Now, all of our output calls, be it `std::printf()` or `std::cout`, will be forwarded over to the `PrintConsole` and display the string messages we want.

Moving on, this is our main application loop:

    int main() {
    	gfxInitDefault();
    	PrintConsole bottomScreen;
    	consoleSelect(consoleInit(GFX_BOTTOM, &bottomScreen));
    	
    	while (aptMainLoop()){
    		hidScanInput();
    		u32 downEvent = hidKeysDown();
    		u32 heldEvent = hidKeysHeld();
    		if ((downEvent & KEY_START) || (heldEvent & KEY_START)){
    			break;
    		}
    		else if ((downEvent & KEY_A) || (heldEvent & KEY_A)){
    			count++;
    			std::cout << "Hello world. Count: " << count << std::endl;
    		}
    		gspWaitForVBlank();
    	}
    	
    	gfxExit();
    	return 0;
    }

A basic application executes their processes through a feedback loop that polls and handles events passed in. You can see that we start by checking the [aptMainLoop()](http://smealum.github.io/ctrulib/apt_8h.html#a84808c36d9a8c389896ecf241c7f89cb) which helps us to process the current Applet service status. You can start to imagine there's a constant feedback loop going on, polling for events at every tick. For each loop iteration, we scan for any user inputs via [hidScanInput()](http://smealum.github.io/ctrulib/hid_8h.html#abbbf0e1f3a79a75e459e19f85a66bee6) to poll from the Human Interface Device input controls.

After scanning, we can obtain input values via [hidKeysHeld()](http://smealum.github.io/ctrulib/hid_8h.html#a68e8fd75a99650db835f045676a47949) and [hidKeysDown()](http://smealum.github.io/ctrulib/hid_8h.html#aa2cababf764bf0b4297dc2e2fffe2a76). Note we use the type `u32` mainly due to the return value types being `u32`, which is an unsigned integer or `unsigned int` type. Masking these values by the bitwise masks, `KEY_A`, and `KEY_START` allows us to detect which button is pressed, and handle accordingly to those button presses. 

By default, when a user presses the Start button, the application exits out. All we need to do is break out of the main feedback loop to quit.

When a user presses the A button, we send out a text message that counts how many times we pressed the A button.

![](https://github.com/tommai78101/homebrew/blob/master/wiki/001-02-hello_world.png)

Finally, we need to call upon [gspWaitforVBlank()](http://smealum.github.io/ctrulib/gsp_8h.html#abf0a992835649b5fe90e95d8a58b8c45) in order to tell the Graphics Service Provider to wait, and to give the `PrintConsole` object the resources to refresh itself. In other words, we are pausing ourselves to share the execution thread to the `PrintConsole` object for it to do its things. Once all of this is done, we loop back to the top of our feedback loop and repeat everything mentioned.

## Object Creating

Now that we have a basic application running, it is time to move on to work on the Output class, and try to incorporate a bare-bone Core Engine, the game engine that will power our Citro3D application. We first need to declare and set up our Output class like this:

    	//Some codes...
    	consoleSelect(consoleInit(GFX_BOTTOM, &bottomScreen));
    	
    	Output output;
    	int count = 0;
    	
    	while (aptMainLoop()){
    	//Some codes...

You can rearrange the code however you want, but the main point to pass on is we need an `Output` object to be declared just before our feedback loop. And what do we do with it? One idea, out of many other ideas, is to have a helper function, such as `print()` to help us print out text messages to the `PrintConsole` object. It doesn't mean the chosen idea is better than the rest, but rather it's just intuitive to call upon `print()`, short and simple. 

Let's add some more:

    	//Some codes...
    	consoleSelect(consoleInit(GFX_BOTTOM, &bottomScreen));
    	
    	Output output;
    	int count = 0;
    	
    	output.print("Press A to send dummy messages.");
    	output.print("Press B to reverse output logs.");
    	output.print("Press START to quit.");
    	output.print(" ");
    	
    	while (aptMainLoop()){
    	//Some codes...

You can see how it's simple to get the point across. You give it a string value, and it prints it out.

Continuing with this, if we can `print()`, then we can also `clear()` the screen output, right? And since we planned to have the output console reverse its orientation, it makes sense to have `setReverseFlag()` and `getReverseFlag()` to set a Boolean flag on and off, as well as to check if its on or off.

Let's go ahead and add `print()`, `clear()`, `setReverseFlag()`, and `getReverseFlag()` to our Output class:

    class Output {
    private:
    	std::vector<std::string> messageLog;
    	bool inReverse;
    	
    public:
    	Output();
    	~Output();
    	void print(const std::string& message);
    	void clear();
    	void setReverseFlag(const bool value);
    	bool getReverseFlag() const;
    };

Let's add code to these new functions in a separate source file. We'll call it `output.cpp` because why not?

    #include "output.h"
    
    Output::Output() : inReverse(false) {
    	this->clear();
    }
    
    Output::~Output() {
    	this->clear();
    }
    
    void Output::print(const std::string& message){
    	this->messageLog.push_back(message);
    	if (this->messageLog.size() > 29){
    		this->messageLog.erase(this->messageLog.begin());
    	}
    	this->printAll();
    }
    
    void Output::clear() {
    	while (!this->messageLog.empty()){
    		this->messageLog.erase(this->messageLog.begin());
    	}
    }
    
    void Output::setReverseFlag(const bool value){
    	this->inReverse = value;
    }
    
    bool Output::getReverseFlag() const {
    	return this->inReverse;
    }

Both the constructor and destructor call upon `clear()` to clear out remaining string values stored in our `messageLog` vector container. When we call on `print()`, we push the string message to our `messageLog`, and then check if the size of the vector container is over 29. 29 is the maximum number of rows of string values that the bottom screen of the Citra emulator can display at any given time. This "magic" number is not defined anywhere in the CTRU library, so feel free to set a #define or `const` statement. `clear()` erases all traces of the string values stored in the `messageLog`. The setter and getter, `...ReverseFlag()` sets the class Boolean member, `inReverse`, and gets the value.

Wait a minute! Why isn't there any `std::printf()` or `std::cout` function to be seen? Earlier on, I mentioned we will be implementing a bare-bone Core Engine. This Core engine will help us manage the `Output` object, and print out the string values that we gave.

Let's start with creating the structure of our Core engine in the header file, `engine.h`. I'm naming it Core, to represent the "core" functionalities for a Citro3D game. Feel free to name the engine and the header file to however you want.

    	class Core {
    	private:
    		Output* output;
    		
    	public:
    		Core(Output* output);
    		~Core();
    		void Update(u32 keyDown);
    	};

Why are we keeping pointers? Remember how I mentioned about the file structure, and how I am going with a centralized common header structure? The downside to this is there will be conflicts with the compiler linking process. It's easier to use forward declarations and pointers/references when using such source code structure, than to work with the conflicting linking errors I had to endure. Later versions of this homebrew application will have more serious linking conflicts, and it is not a happy thing to encounter.

We first pass in a pointer to the `Output` object via the constructor. And then we can use `Update()` in our main feedback loop to poll for input events.

The Core engine's source code is as follows:

    #include "core.h"
    
    Core::Core(Output* out){
    	this->output = out;
    	this->output->print("Initializing core.");
    }
    
    Core::~Core(){
    	this->output->print("Deinitializing core.");
    }
    
    void Core::Update(u32 keyDown){
    }

Yes, it is that *bare-boned*.

We are only making the `Core` engine to call on `print()` to the `Output` object, so nothing significant is shown. However, this also shows the most important aspect in our game engine architecture, the initialization phase, the update phase, and the exit phase. **The Initialization Phase** is typically the phase where you load and initialize your game objects. **The Update Phase** is where you update each and every game objects you have loaded into your game engine. Game logic, physics, rendering, conditions checking, etc., all happens here in the Update Phase. And finally, **The Exit Phase** is where you delete loaded game objects, free up memory and resources, and do some finalizing touches before exiting the application and processes. 

This is your game engine, and you are free to experiment and extend features within. Most importantly, is the 3 Phases must be present in your game engine, so your application will be easier to work with.

Now, we can start handling the Console Orientation!

## Flipping the Console!

You have noticed not once do we mention any `std::printf()` or `std::cout` anywhere. That's because I left it all until now to explain about how the `PrintConsole` printing works.

If you didn't specify `std::printf("\n")` or `std::cout << std::endl`, and continuously print your string values without any whitespaces to the `PrintConsole`, it will output the message in the direction from the top left corner to the bottom right corner, going horizontally first, before moving to the next row, starting from the top, ending at the bottom. You cannot print messages going in the opposite way.

So, do we do it? We "trick" the user by first specifying the text cursor positions, before printing the messages. You can see this "trick" in the `common.h`, where I used the following code:

    static inline std::string text(int row, int column, std::string message, int color = 37) {
    	std::stringstream ss;
    	ss << "\x1b[" << row << ";" << column << "H";     //Changes the text cursor position.
    	ss << "\x1b[" << color << "m";                    //Changes the text color.
    	ss << message;
    	ss << "\x1b[" << 37 << "m";                       //Resets the text color to white.
    	std::cout << ss.str() << std::endl;
    	return ss.str();
    }

`PrintConsole` supports [CSI Codes](https://en.wikipedia.org/wiki/ANSI_escape_code#CSI_codes), which is helpful for setting where the text cursor is to be positioned, and set the desired text colors. The `\x1b` is the ESC character code, to tell `PrintConsole` this is an Escape Code. The comments above show the syntax for doing the specified operations. 

Why do I need to do a static inline with a `std::stringstream` buffer? I could have done this:

    void DO_NOT_DO_THIS(){
    	std::cout << "\x1b[" << 10 << ";" << 6 << "H" << "Hello world." << std::endl;
    }

But it will cause problems, which looks like this:

![](https://github.com/tommai78101/homebrew/raw/master/wiki/001-03-error.png)

You have to convert all of the text into std::string(), and then gracefully let the `std::stringstream` handle the encoding from `char` to `std::string`. I could be wrong here, but it's a nice precaution to take.

With the required knowledge for printing text messages at any positions, we can now go back to the `Output` class header and source files and add this in:

`output.h` code:

    class Output {
    private:
    	std::vector<std::string> messageLog;
    	bool inReverse;
    	
    public:
    	Output();
    	~Output();
    	void print(const std::string& message);
    	void clear();
    	void printAll();   //  <-------------------  THIS LINE HERE!
    	void setReverseFlag(const bool value);
    	bool getReverseFlag() const;
    };

`output.cpp` code:

    //Some codes...
    void Output::clear() {
    	while (!this->messageLog.empty()){
    		this->messageLog.erase(this->messageLog.begin());
    	}
    }
    
    //<------------  ADD BELOW CODE ------------->
    void Output::printAll(){
    	//Max rows count = 29.
    	consoleClear();
    	if (this->inReverse){
    		for (size_t i = 0; i < this->messageLog.size(); i++){
    			text(i, 0, this->messageLog[this->messageLog.size() - i - 1]);
    		}
    	}
    	else {
    		for (size_t i = 0; i < this->messageLog.size(); i++){
    			text(i, 0, this->messageLog[i]);
    		}
    	}
    }
    //<------------  ADD ABOVE CODE ------------->
    
    void Output::setReverseFlag(const bool value){
    	this->inReverse = value;
    }
    //Some codes...

With the additional `printAll()` code (hopefully pointed out as much as possible), we can print all of the string messages we have passed to `Output` to store in our `messageLog` to the screen. Since we will be printing them in reverse orientation, it's a good idea to call on [consoleClear()](http://smealum.github.io/ctrulib/console_8h.html#ac62c34a3fa2a6403c690dd80022b3e34) to clear the `PrintConsole` before printing whatever we want. With the static inline `text()` function placed in the `common.h`, we can print the messages from the beginning of the `messageLog` vector container to the end, or vice versa from the end to the beginning. Even though in the end the string messages will still print out in the direction from top to bottom, we "tricked" the user by printing the most recent text messages from the top to the bottom and subsequently print the next most recent and so on, rather than the least recent text messages and print the next least recent and so on.

And there you have it! We have "flipped" the Console Orientation!

Forward Orientation:

![](https://github.com/tommai78101/homebrew/raw/master/wiki/001-04-forward.png)

Reverse Orientation:

![](https://github.com/tommai78101/homebrew/raw/master/wiki/001-05-reverse.png)

Stay tuned for the next tutorial!
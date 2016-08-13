# Homebrew

Testing homebrew stuffs.

This project uses Eclipse C/C++ for homebrew application development, and Citra 3DS emulator for homebrew debugging/testing.

### Commit Link

https://github.com/tommai78101/homebrew/commit/3558d1d3ecf8aacb301941e76e5ff9596c4f0fe3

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
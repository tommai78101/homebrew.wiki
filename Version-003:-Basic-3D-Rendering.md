**Please read [wiki](https://github.com/tommai78101/homebrew/wiki) to see past progress and more information about this project.**   
**Everything uses open-source libraries to develop applications for Citra 3DS emulator, which is also open-source.**   

# Homebrew

Testing homebrew stuffs.

This project uses Eclipse C/C++ for homebrew application development, and Citra 3DS emulator for homebrew debugging/testing.

### Commit Link

https://github.com/tommai78101/homebrew/tree/eed1d0621d22f6b9fc22f2ae54126b1aa9b1fcf8

### Purpose

To display 2 fully rotating 3D cube models. To understand how to handle vertex buffers and iterating through a list of entities to update and render them.

### Results

Citra 3DS Qt result:

![](http://i.imgur.com/n8RtETY.png)

### Known Issue

* **(July 18, 2016):** Application will crash when quitting (by pressing Start button). Later versions do not have this issue.
* Do not run with citra.exe (Non-Qt build), as it does not support hardware rendering nor is it configurable.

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

## Restructuring the Code

In this next lesson, we are to separate some common `Core` engine code into their own independent classes. These classes will help make the distinction more clear, and give the code a nice clean-up. In other words, we are refactoring our code, so we can expand further on its functionalities.

A nice little thing that Github provides is a feature to compare previous commits. [Here is the official Github Help article](https://help.github.com/articles/comparing-commits-across-time/) that discusses about this feature. And [here](https://github.com/tommai78101/homebrew/compare/99a7b52511d61cbcf88a2c459ab0a7704d62bf41...eed1d0621d22f6b9fc22f2ae54126b1aa9b1fcf8) is where you can see the changes I did.

Some of the significant changes made were the modification of the `Makefile`, adding code to the `Core` engine, and creating new code for the `Engine` and `Entity` classes. For the `Core` engine, it makes sense to add a bit more code to our PICA200 shader code, therefore, we will cover this later on.

## To be Continued...
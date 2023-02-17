Getting all the toolchain working for talking from your computer to the Daisy Seed requires a few things installed first. Maybe you already have some of these; if so, great! 

## 1. Command Line Tools

First we need a few command line tools like git, make, dfu-util etc. There's a simple installer wizard we can use to do this:
- **Windows** [Daisy Toolchain Installer for Windows](https://media-obsy-dev.fra1.cdn.digitaloceanspaces.com/installers/DaisyToolchain-1.0.0-win64.exe)
- **Mac M1/M2** [Toolchain installer for Apple Silicon (M1/M2)](https://media-obsy-dev.fra1.cdn.digitaloceanspaces.com/installers/DaisyToolchain-macos-installer-x64-0.1.3-ARM.pkg)
- **Mac Intel** [Toolchain installer for Intel](https://media-obsy-dev.fra1.cdn.digitaloceanspaces.com/installers/DaisyToolchain-macos-installer-x64-0.1.2.pkg)

## 2. Source Code

There are different options here. We'll describe one for if you prefer to use Max/MSP gen~, another if you prefer coding in C++ in a code editor like Visual Studio, another if you prefer to do C++ via the Arduino IDE.  You can try them all if you want.

### For Max/MSP gen~ development via Oopsy

[Oopsy](https://github.com/electro-smith/oopsy) is a tool to quickly write audio signal algorithms in gen~ and flash them to the Daisy hardware, without writing any code. 

[![Oopsy on Youtube](https://img.youtube.com/vi/fbd1CASqUmI/0.jpg)](https://www.youtube.com/playlist?list=PLZbxc8QYjD1eJHJEjzDkNB_zshbnVN6CH)

You'll need either a fully licensed copy of Max, or a demo that hasn't expired. Note: Max for Live isn't enough. 

If you have Visual Studio Code installed: open a window from your home Documents/Max 8/Packages folder, and from there open up a Terminal view. Make sure you are in the Documents/Max 8/Packages path. 

If you don't have Visual Studio Code, just open a terminal window that has git enabled. On Mac that should be any terminal, on Windows it could be the Git for Windows terminal. Type `cd '~/Documents/Max 8/Packages'` to get to the Documents/Max 8/Packages path.

Note, **it has to be this Documents/Max 8/Packages folder**, otherwise Max won't find the Oopsy toolchain

Clone the Oopsy repo via git:

`git clone -branch bootloader-additions --recursive https://github.com/electro-smith/oopsy.git`

It will take a few minutes. Note that we are using --recursive to get all the submodules we need. 

We are using the branch "bootloader-additions" which has better support for custom Seed boards.

Next navigate into the DaisyExamples folder:

`cd oopsy`

And run a script that will build all the libraries:

`./install.sh`

That's it! We'll review this again on the first day if you have any troubles. For more nitty gritty details see [https://github.com/electro-smith/DaisyWiki/wiki/1.-Setting-Up-Your-Development-Environment]()

### For C++ development

Download and install the [a recent version of VS Code](https://code.visualstudio.com/), if you don't already have it.

Open Visual Studio Code window from your home Documents folder, and from there open up a Terminal. 
(Or, open a Git for Windows terminal and type `cd '~/Documents'`

Clone the Daisy Examples repo via git:

`git clone --recursive https://github.com/electro-smith/DaisyExamples`

It will take a few minutes. Note that we are using --recursive to get all the submodules we need. 

Next navigate into the DaisyExamples folder:

`cd DaisyExamples`

And run a script that will build all the Daisy libraries:

`./rebuild_all.sh`

It will take a few minutes.

### For development via the Arduino IDE

[![youtube](https://img.youtube.com/vi/VmwmEUITAQU/0.jpg)](https://youtu.be/VmwmEUITAQU)

Notes from Nick Donaldson of Infrasonic Audio:

* Install [Arduino IDE](https://www.arduino.cc/en/software) (2.0+ preferred)
* Add Arduino support for STM32 boards
* Install DaisyDuino Library
* Install [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html)*
* [Official Electrosmith Guide](https://github.com/electro-smith/DaisyWiki/wiki/1a.-Getting-Started-(Arduino-Edition)) - or just watch the video on the next slide
* *This part annoyingly requires giving your name and email. The installer is also broken on macOS. To fix it:
* Download and unzip STM32CubeProgrammer
* Right click on SetupSTM32CubeProgrammer-2.12.0 and choose “Show Package Contents”
* Go to Contents > MacOS and double click on SetupSTM32CubeProgrammer-2_12_0_macos
* Open security settings and allow the program to run from an unverified developer

Blink Example - Building & Flashing (1/2)

* AKA “did we install our toolchain correctly”?
* Open the Blink example
* File > Examples -> 01.Basics > Blink
* Select the correct board (Generic STM32H7 Series)
* Tools > Board > STM32 MCU Based Boards > Generic STM32H7 Series
* Select the correct “part number”
* Tools > Board part number > Daisy Seed
* Choose DFU (Direct Firmware Upload) upload method
* This is how we flash programs to the Seed over the USB connection
* Tools > Upload method > STM32CubeProgrammer (DFU)
* Other options can remain at defaults
* On the Seed, hold the “BOOT” button and press and release “RESET” to put the Seed into bootloader mode (ready to flash new program)
* Yes, you have to do this every time for DFU flashing
* Click on the “Upload” button (circular button with right arrow) in the Arduino IDE
* Wait awhile for it to compile and flash…
* If all goes well, a red LED on the Seed should start blinking
* Common Problems
* Forgot to put the Seed into bootloader mode
* Didn’t choose the correct board or upload mode in the Arduino configuration




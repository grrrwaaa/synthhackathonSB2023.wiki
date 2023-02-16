## Setting up a new project

**Max/MSP gen~ via Oopsy**

- Create a new Max patcher
- Save the patcher on disk (you must save it somewhere for Oopsy to work)
- Add a [gen~] object. You might want to give it a name, e.g. [gen~ @title myseed]
- Add a [bpatcher oopsy] object to the Max patcher. 
- For a quick test example, you could double-click the gen~ object to open the gen patcher, and change the [+] object into a [noise] object. 
- Turn on audio in the patcher to ensure that gen~ will compile. 
- You can press the button to compile & generate the firmware code. If the Seed is ready for flashing, it will also try to flash the seed.
- Now every time you save the Max patcher, Oopsy will compile & generate the firmware and try again to flash the Seed.

**C++ via Arduino**

- Open an example to start from, e.g. File > Examples -> 01.Basics > Blink
- Save it with a new name somewhere. 
- Select the correct board (Generic STM32H7 Series): Tools > Board > STM32 MCU Based Boards > Generic STM32H7 Series
- Select the correct “part number”: Tools > Board part number > Daisy Seed
- Choose DFU (Direct Firmware Upload) upload method. Tools > Upload method > STM32CubeProgrammer (DFU)
- Other options can remain at defaults

**C++ via command line**

The easiest way is to copy one of seed example folders in `DaisyExamples/seed` and rename it as you need. Blink is a minimal example. 

## Flashing a Daisy Seed

Connect the Daisy Seed to your computer with a USB cable.

To get the Daisy Seed in DFU mode (ready to receive new firmware), hold the BOOT button down, press the RESET button, then release the BOOT button:

[[/images/bootloader-small.png|Hold boot, press reset, release boot]]

Yes, you have to do this every time for flashing the Seed.

Now you can send firmware to the Daisy according to the environment used:

- **Max/MSP gen~ via Oopsy**: Press the button on the Oopsy object in your patch.  (If the seed isn’t in DFU mode, you’ll get the message “daisy not ready on USB”.)

- **C++ on the command line:** Make sure your terminal is navigated to the same folder as your .cpp file and Makefile, then type `make` then `make program-dfu`

- **Arduino IDE**: Click on the “Upload” button (circular button with right arrow) in the Arduino IDE

Wait awhile for it to compile and flash

If all goes well, a red LED on the Seed should start blinking

## Common Problems

- Forgot to put the Seed into DFU flashing mode
- Arduino: Didn’t choose the correct board or upload mode in the Arduino configuration
- Windows: USB device driver not installed. Open the device manager (windows button, type "devmgr" and open Device Manager, and look in “Other Devices”. If you have something that says “DFU in FS mode” with a warning flag, it means you need to install a driver for it.
The easiest way is to download & install Zadig as described here: https://github.com/electro-smith/DaisyWiki/wiki/Using-Zadig-to-Reset-USB-Driver-(Windows-Only)  


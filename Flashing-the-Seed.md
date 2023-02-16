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

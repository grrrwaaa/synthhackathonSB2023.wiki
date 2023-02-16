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

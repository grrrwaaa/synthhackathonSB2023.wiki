## Important!!

Whatever your circuit, **always connect the AGND pin to the DGND pin!**
If they’re not connected together your circuit will not work.

Usually you will want to connect AGND and DGND to a common ground path on your breadboard or circuit. 

![Daisy Seed pinout](https://images.squarespace-cdn.com/content/v1/58d03fdc1b10e3bf442567b8/1638921637961-UEMNQ2S8CS4V1M040IVQ/Daisy_Seed_pinout.png?format=750w)

## Audio input / output

For audio jacks, connect the ground (shield) of the jack to the common AGND/DGND ground. 

Connect the left/tip and right/ring pins of a stereo audio jack to the corresponding audio pins (input: pins 16 and 17; output: pins 18 and 19). If using mono jacks, connect each tip to the corresponding pin. 

The line out has an impedance of 100R and the level might be a little hot for headphones. You could scale this down in the software, or in a circuit. For an example of adding a volume control, have a look at the [Daisy Pod schematic](https://github.com/electro-smith/Hardware/raw/master/reference/daisy_pod/ES_Daisy_Pod_Rev3.pdf). 

## Potentiometers and other analog voltage divider components

Use one of the pins that supports Analog/ADC. 

Connect the inner terminal of the pot to this pin. Connect one outer terminal to common ground; connect the other terminal to pin 21 (the 3.3V reference voltage from the Daisy). 

For active inputs, note that the input should be within 0v to 3.3v for most GPIO pins. 

## Switches and other passive digital inputs

Connect the ground terminal of the switch to common ground, and the other switch terminal(s) to digital pin(s) on the Seed. 

## LED and PWM

Connect the ground terminal of the LED or PWM output to common ground, and the other terminal to digital pin(s) on the Seed via an appropriate resistor for the component. For LEDs it could be 1K, 10K etc.  
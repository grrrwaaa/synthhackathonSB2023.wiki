## How to configure Oopsy for your circuit components

To flash firmware to the Seed we need to create a JSON configuration file. Oopsy comes with configuration files for existing hardware, such as Daisy Pod, Noise Engineering Versio modules, etc., but for a custom seed project we need to make our own. 

It could be a good idea to store this JSON file in the same folder as your patcher. The path to this JSON file can be configured in the `[oopsy]` patcher using either the "browse" button, by sending the `target path_to_your_json` message to it, or including it in the `[oopsy]` patcher arguments.

Here is a minimal starting point:

```json
{
	"name":"myseedproject",
	"som": "seed",
	"defines": {},
	"components": {},
	"aliases": {}
}
```

- `name` you can call it anything you like. This will be the name of the firmware file generated. 
- `som` leave it as `seed` -- this defines what Daisy microcontroller type we are flashing onto.
- `components` is where to define what circuit components are connected to the Seed.

### Components

The components section is where we define what circuit components we have connected to the Seed's pins, and gives them names so we can access them from gen~. 

For example, here's adding a single potentiometer to pin 21, and calling it "knob":

```json
{
	"name":"myseedproject",
	"som": "seed",
	"defines": {},
	"components": {
		"knob": {
            		"component": "AnalogControl",
           		"pin": 21
        	}
	},
	"aliases": {}
}
```

With that definition, any `[param knob]` object in the gen~ patcher will output the value of a potentiometer (or any other variable voltage) connected to the Daisy GPIO pin 21. 

Here are the available input component types:

Component | Pin description | Notes
-- | -- | --
AnalogControl | Single pin | Any analog input -- CV, potentiometer, or otherwise. Ensure the pin is a valid analog input!
GateIn | Single pin | A GPIO serving as a digital on/off input
Switch | Single pin | A momentary or toggle switch
Switch3 | {"a": (pin), "b": (pin)} | A SP3T switch with the outer terminals connected to "a" and "b"
Encoder | {"a": (pin), "b": (pin), "click": (pin)} | A rotary encoder with a momentary pushbutton shaft

Here are the available output component types:

Component | Pin description | Notes
-- | -- | --
GateOut | Single pin | A GPIO serving as a digital on/off output
Led | Single pin | An LED (or PWM output)
CVOuts |  | One of two 12bit DAC outputs on the Daisy
RgbLed | {"r": (pin), "g": (pin), "b": (pin)} | An RGB LED

Note that the component names are case sensitive.

For example, the following JSON configures a seed breadboard with a variety of different components:

```json
{
    "name": "myseed",
    "som": "seed",
    "defines": {},
    "components": {
        "button1": {
            "component": "GateIn",
            "pin": 12
        },
        "sw1": {
            "component": "Switch",
            "pin": 27
        },
        "sw2": {
            "component": "Switch3",
            "pin": {
                "a": 1,
                "b": 2
            }
        },
        "knob1": {
            "component": "AnalogControl",
            "pin": 21
        },
        "knob2": {
            "component": "AnalogControl",
            "pin": 15
        },
        "encoder": {
            "component": "Encoder",
            "pin": {
                "a": 26,
                "b": 25,
                "click": 13
            }
        },
        "led1": {
            "component": "Led",
            "pin": 20
        },
        "rgbled1": {
            "component": "RgbLed",
            "pin": {
                "r": 17,
                "g": 24,
                "b": 23
            }
        },
        "cvout": {
            "component": "CVOuts"
        }
    },
    "aliases": {}
}
```

### Aliases

The "aliases" field allows you to provide alternate names for a component. So for example, if you created the aliases below, you could get the value of the component called "knob1" using a `[param pot1]` or `[param pot]` object in gen~:

```json
"aliases": {
    "pot": "knob1",
    "pot1": "knob1"
}
```

## Patching for Oopsy

### Getting inputs & outputs

To get the stereo audio inputs, use `[in 1]` and `[in 2]` objects. The range is -1 to +1. The sample rate is defined in the [oopsy] object.

To set the stereo audio outputs, use `[out 1]` and `[out 2]` objects. The range is -1 to +1. The sample rate is defined in the [oopsy] object.

To access any of the GPIO components, use `param` objects with names that correspond to the control's name. Make sure to add @min and @max values to define the maximum range that this param object can output. E.g. `[param knob @min 0 @max 10]` maps to whatever "knob" is in the JSON configuration (in components or aliases) and the voltage will be mapped to a range of 0 to 10 within the gen~ patcher.  

Most components will update at block rate, though AnalogControl and CVOuts may be slightly slower. The default block size is 48 samples (1ms at 48kHz sample rate), but you can change this via the [oopsy] object interface.

For component outputs, you will need to create a named `out` object with a unique index. For example, `[out 3 led1]` will output to whichever GPIO pin is mapped to "led1" in the JSON file. Just make sure you don't use [out 3] for anything else!

### Tips

- Digital outs will be high if the gen~ signal is greater than zero. Digital outs shorter than one block size might be missed, but example subpatchers are included for automatically extending triggers so that this doesn't happen.

- AnalogControl inputs will probably want some smoothing or filtering to eliminate noise/stepping etc. -- some example subpatchers are included for this purpose.

- Voltage events shorter than the block rate might be missed by GPIO inputs. Aim to design your circuits such that such tiny triggers are not generated. 


## MIDI 

In `defines` we can add any C++ `#define` values we want. Two in particular can be used to add MIDI input/output handling:

- `"OOPSY_TARGET_HAS_MIDI_INPUT": 1` will configure the USART 1 pins for use as a MIDI port to handle MIDI input signals.
- `"OOPSY_TARGET_HAS_MIDI_OUTPUT": 1` will configure the USART 1 pins for use as a MIDI port to handle MIDI output signals. 

Both MIDI input and output can be supported at once. They use the This USART 1 on pins 13 and 14 of the Daisy Seed.

For how to use MIDI in the gen~ patcher see the [MIDI input](https://github.com/electro-smith/oopsy/wiki/MIDI-Input) and [MIDI output](https://github.com/electro-smith/oopsy/wiki/MIDI-output) wiki pages.

## Sending data from Arduino or ESP32 to Daisy via MIDI:

1) In arduino IDE, Sketch > Include Library > Library Manager: Add "MIDI Library" by Francois Best

2) Example sketch -- outputs a random value on CC 42 every 250ms:

```C
#include <MIDI.h>
MIDI_CREATE_DEFAULT_INSTANCE();

void setup() {
    MIDI.begin(MIDI_CHANNEL_OMNI);
}

void loop() {
    int ccval = random(127);
    MIDI.sendControlChange(42, ccval, 10);
    delay(250);
}
```

You can add as many CC parameters as you want. You can also send a lot faster than this. You need to Delay at least 4ms for each message sent, e.g. if you send 4 messages, use Delay(16). 

3) Breadboard:

Connect the Tx (UART Tx / Serial Tx) pin of the Aduino/ESP32 to pin 15 (USART Rx) on the Daisy
Also bridge the ground connections for both microcontrollers

4) Oopsy JSON:

Add MIDI input to the "defines" section, e.g.:

```json
{
    "name":"myseedproject",
    "som": "seed",
    "defines": {
        "OOPSY_TARGET_HAS_MIDI_INPUT": 1
    },
    "components": {},
    "aliases": {}
}
```

5) gen~ patch:

Add a `[param midi_cc42 @min 0 @max 127]` object to receive the MIDI data.

Use as many param midi_ccXX inputs as you are sending from the arduino. 

## Other Resources

[Repository](https://github.com/electro-smith/oopsy)

[Academic paper at NIME](https://nime.pubpub.org/pub/0u3ruj23)


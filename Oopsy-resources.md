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

"aliases": {
    "pot": "knob1",
    "pot1": "knob1"
}

### MIDI 

In `defines` we can add any C++ `#define` values we want. Two in particular can be used to add MIDI input/output handling:

- `"OOPSY_TARGET_HAS_MIDI_INPUT": 1` will configure the USART 1 pins for use as a MIDI port to handle MIDI input signals.
- `"OOPSY_TARGET_HAS_MIDI_OUTPUT": 1` will configure the USART 1 pins for use as a MIDI port to handle MIDI output signals. 

Both MIDI input and output can be supported at once. They use the This USART 1 on pins 13 and 14 of the Daisy Seed.

## Other Resources

[Repository](https://github.com/electro-smith/oopsy)

[Academic paper at NIME](https://nime.pubpub.org/pub/0u3ruj23)


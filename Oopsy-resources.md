## How to configure Oopsy for your circuit components

To flash firmware to the Seed we need to create a JSON configuration file. Oopsy comes with configuration files for existing hardware, such as Daisy Pod, Noise Engineering Versio modules, etc., but for a custom seed project we need to make our own. 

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
- `components` is where to define what circuit components are connected to the Seed, and where, and how we can access them from gen~:

Component | Pin description | Notes
-- | -- | --
Switch | Single pin | A momentary or toggle switch with an internal pullup
Switch3 | {"a": (pin), "b": (pin)} | A SP3T switch with the outer terminals connected to "a" and "b"
Encoder | {"a": (pin), "b": (pin), "click": (pin)} | A rotary encoder with a momentary pushbutton shaft
GateIn | Single pin | A GPIO serving as a gate input
AnalogControl | Single pin | Any analog input -- CV, potentiometer, or otherwise. Ensure the pin is a valid analog input!
Led | Single pin | An LED (or PWM output)
RgbLed | {"r": (pin), "g": (pin), "b": (pin)} | An RGB LED
GateOut | Single pin | A GPIO serving as a gate output
CVOuts | Single pin | One of two DAC outputs on the Daisy

Note that these names are case sensitive.

In `defines` we can set any C++ `#define` values we want. There are a handful available:

- `"OOPSY_TARGET_HAS_MIDI_INPUT": 1` will configure the UART pins for use as a MIDI port to handle MIDI input signals.
- `"OOPSY_TARGET_HAS_MIDI_OUTPUT": 1` will configure the UART pins for use as a MIDI port to handle MIDI output signals. Both MIDI input and output can be supported at once. 

## Other Resources

[Repository](https://github.com/electro-smith/oopsy)

[Academic paper at NIME](https://nime.pubpub.org/pub/0u3ruj23)


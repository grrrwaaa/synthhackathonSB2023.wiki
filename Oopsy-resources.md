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

For `name` you can call it anything you like. This will be the name of the firmware file generated. 

For `som` leave it as `seed` -- this defines what Daisy microcontroller type we are flashing onto.

In `defines` we can set any C++ `#define` values we want. There are a handful available:

- `"OOPSY_TARGET_HAS_MIDI_INPUT": 1` will configure the UART pins for use as a MIDI port to handle MIDI input signals.
- `"OOPSY_TARGET_HAS_MIDI_OUTPUT": 1` will configure the UART pins for use as a MIDI port to handle MIDI output signals. Both MIDI input and output can be supported at once. 

## Other Resources

[Repository](https://github.com/electro-smith/oopsy)

[Academic paper at NIME](https://nime.pubpub.org/pub/0u3ruj23)


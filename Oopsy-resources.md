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



## Other Resources

[Repository](https://github.com/electro-smith/oopsy)

[Academic paper at NIME](https://nime.pubpub.org/pub/0u3ruj23)


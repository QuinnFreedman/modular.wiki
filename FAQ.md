## Can I buy these modules anywhere? Will you ever sell them?

I will never personally sell them pre-built because I don't have the time or interest to hand assemble them and that would also make them more expensive than I think they should be. But, I encourage anyone who wants to to manufacture these designs commercially. They are licensed CC-BY-SA so you are allowed to profit from them.

In the future, I will upload and publish the PCB designs as PCBway "projects" so you can order them directly from the manufacturer with one click. For now, you will have to upload the designs yourself.

## How much do the modules cost to assemble?

The cost varies between modules but I try hard to make them all in $15-$20 range. The price breakdown works out about like this:

* **$1-5 : PCB.** Printing from PCBway is 5 boards for $5, plus $20 shipping. So depending on how you count, this could be $1 or $25. But, if you are ordering a whole set of boards at once and plan on making multiple copies of some or sharing with friends, the per-module price comes out pretty low.
* **$5-10 : Knobs & jacks.** Potentiometers are about $1/each. Jack sockets are about $0.25/each. Switches and rotary encoders can be >$2 each. On an average module, this adds up to <$10.
* **$3-5 : Arduino nano.** Genuine nanos are $20 but you can get clones for much cheaper. If you buy 5-10 at a time, you can reasonably get them for $3.50/ea.
* **<$5 : IC chips.** An average module has 1-3 extra chips (mostly DACs and Amps). These can be $0.5-$2/each.
* **Basically free : LEDs, resistors, capacitors.** If you buys these in kits, the price per component is only a few cents.

I don't count the faceplates in the cost because they can vary so wildly. Getting them custom machined and anodized from aluminum is quite expensive, but you can 3D-print them or drill them out by hand for free.

## Ok but how much do I *actually* need to spend to get started right now?

I work hard to make Eurorack as accessible as possible but it's never going to be free. If you have no existing Eurorack hardware at all, I wouldn't recommend getting started in unless you're willing to put down at least $600 on a synth.

In order to make a good handful of the modules I have posted here, I think it's reasonable to expect to spend at least $100 on components to start out -- between ordering kits full of generic components, plus all the shipping costs for the components listed above, and maybe some extra components from buying in bulk. You'll probably also need at least $60 for a soldering iron, solder, wire cutters, etc.

The most basic case and power supply will cost you another $150-$200. If it's not included in your case, you will also need at least $150 for an audio output module.

That leaves around $250 for buying commercial modules to supplement the ones that you can DIY. For a lot of manufacturers, that's not enough to buy even a single module. But, if you are willing to buy DIY kits and look for deals on used modules, that might be enough to buy two or 3 modules. I recommend an oscillator, filter, and a VCA, or maybe a effect like reverb/delay (at least until I get around to making my own versions of those modules).

## Why don't you list the power consumption of your modules? (Or, what do I do when my PSU runs out of power?)

There are a few reasons.
1. Power consumption changes with the resistor values you use (in some cases). Often, the exact resistor value doesn't matter and I want to encourage you to use what you have, but that will change the power characteristics. Plus, I'm always fine tuning modules and it would be one more thing to update each time I make a change.
2. All of my Arduino-based modules get power by connecting the Eurorack 5v rail directly to the Arduino's `5v` pin. But, if 5v power was an issue for you, you could instead run power from the +12v rail to the Ardiono's `Vin` pin to use the Arduino's internal regulator to power the module instead. (Just use a 10-pin ribbon connector, leaving the top 3 power pins unconnected. Then, solder an extra jumper wire going from the (new) top pin to the Arduino's pin -- [see diagram](https://division-6.com/media/Eurorack-Power-Pinouts.png)). Many PSUs can supply a lot more current at +12v, since that's what most modules use the most of.
3. My mutimeter doesn't actually have a current measuring mode, and calculating it on paper sounds tedious.
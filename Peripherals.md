In addition to the modules in this repository, you will need a few extra components to make a working synth. If you are new to Eurorack, you will need a case, powersupply, audio interface, and cables. Additionally, there aren't enough modules here yet to make a fully working synth so you will probably want to buy a few commercial modules. So what do you need?

## Cases

Modules on their own are just a faceplate with some circuit boards on the back. To make them usable, you will probably want a rack to mount them in.

Cases are one of the most common parts to DIY. A case can really be anything as long as it has mounting rails the right distance apart. There aren't any plans for building cases in this repo but you should be able to find a bunch of examples online.

If you want to buy a case, here are some ideas:

1. [TipTop Happy Ending](http://tiptopaudio.com/happyendingkit/) is pretty much the cheapest "case" in the game. It's what the first case I personally used. It's... fine. For the price (80% of which is just the power supply) you can't really complain, but it's not the nicest thing in the world. Plus you will need to buy separate audio/midi input/output modules anyway so are you really saving any money?
2. People often say the [TipTop Mantis](http://tiptopaudio.com/mantis) is the best HP-per-dollar value out there. Even if you don't think you're getting a very big synth to start with, it is nice to have space to grow so you dont have to go buy another case if you do. But, again, I'm not a huge fan of the plastic-y look of this case and the lack of features.
3. [Intellijel's cases](https://intellijel.com/shop/cases/) are a little pricier but very popular. They have some I/O, power, and other cool features built into the case itself, plus you get to use Intellijel's 1U tiles. (Also, keep in mind that you have to pay extra for the corresponding tile to use some of the case's "built-in" features.)
4. The [Nifty Case](https://www.cre8audio.com/niftycase) is another option that is popular with beginners. Again, there is some stuff built in to the case (power, audio out and midi in). I haven't used it personally, but is probably what i would recommend for someone starting out. When you take into account the price of a power supply, audio interface and midi input, it's the best deal I have found. One thing to keep in mind: all my designs are skiff-friendly, meaning they will fit in this case, but most other DIY projects mount their PCBs sideways and so might not fit in this case.
5. The [Befaco Jumpskiff](https://shop.befaco.org/en/power-solutions/506-jumpskiff-diy-kit.html) is a pretty cool-looking DIY kit.
6. [Ikocase](https://www.etsy.com/shop/Ikocase) is a hand manufacturer of wooden cases with built-in power supplies on Etsy at pretty competitive costs.

## Power Supplies

Modules need power. Some cases come with power supplies built in while others require you to buy dedicated power modules. I personally use TipTop's Micro Zeus, which is an example of such a module. It's never let me down, but it does take up some precious rack space and the ribbon-style flying bus is a little messy.
If you want to build your own power supply, it is possible. [Look Mum No Computer has a video](https://www.youtube.com/watch?v=4T6J-K8_yk4) explaining how to do it and it looks pretty easy. [Frequency Central](https://frequencycentral.co.uk/product/fc-power/) also has a relatively inexpensive kit. Proceed with caution, though, since the power supply is the one thing all your modules depend on. If you make a mistake building it you could risk frying all your expensive modules.

## Power Cables

You will need to plug your modules into your power supply using ribbon cables like [this](https://www.sweetwater.com/store/detail/4msMultPwr16P--4ms-multi-power-cable-16-pin). They will all be 16 pins (2x8) on the side that plugs into the power supply, but they may be 16 or 10 pins ([like this](https://www.sweetwater.com/store/detail/EuroPC10-16--tiptop-audio-10-to-16-pin-eurorack-module-power-cable)) on the module side depending on if the module requires 5v power or not. You can buy them in bulk for not too much money but you can also very easily make your own. You can buy spools of ribbon cable (probably 20 wires wide), cut it into lengths, strip it down to 10 or 16 wide, and then crimp some "IDC" connectors on the end. You can crimp them with a hammer or pair of pliers but a $15 "IDC crimp tool" makes the process much easier. You can use the traditional gray with a red stripe, but you can also use rainbow cable or any other color. Just make sure you can tell which side is supposed to face down.

**Note: Make sure you orient your cables correctly! For Eurorack cables, the red wire (carrying 12v) always faces DOWN, and the bump on the connector always faces RIGHT when you plug it in (no matter which side you are plugging in).**

[Here is a very detailed video outlining the whole process of making or salvaging ribbon cables](https://www.youtube.com/watch?v=tok3l28D55k) 

## Input / Output

No matter how you want to use your synth, you will need some way to get audio out of it. You may also want a way to get audio in and and other signals in and out. If you are going the minimal cost rout, this may be your biggest expense.

> The voltages that Eurorack uses internally are much higher than what most audio equipment uses to encode sound. So you can't just plug your headphones or an electric guitar into a standard Eurorack socket, even if the physical connectors would match. 

Once you get the audio out of your case, if you want to digitally record it, you will need yet another audio interface to convert that line level analog signal into a digital one. There are some Eurorack modules that output digital data over USB directly, but they are expensive.

* I personally use the [Happy Nerding OUT](http://www.happynerding.com/category/out/) module. It's a very solid output module, but I'm not sure I can whole-heatedly recommend it unless you are 100% sure you will never want to put any audio into your synth or do some other I/O related task.
* [Intellijel's Audio Interface](https://intellijel.com/shop/eurorack/audio-io/) offers line level audio both audio in and out, although it doesn't have a dedicated headphone output. Their [Outs](https://intellijel.com/shop/eurorack/outs/) module does have headphone out, but no input. They also sell a MIDI input module.
* [Expert Sleeper's ES-9](https://www.expert-sleepers.co.uk/es9.html) is a pretty amazing interface for all kinds of things it gives you line level and headphone outs, as well as a digital USB out that can go directly to your computer. Additionally, you can send audio and cv in from your DAW via the same connection. The downside is that the module is very large and also costs at least double anything else on this list.

## Cables

Get some
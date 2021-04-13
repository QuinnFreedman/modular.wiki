Although I've tried to keep the builds as simple as possible with low component counts, you will still need to buy a few different components for each module. Instead of listing what to buy, where to buy it, what other options are compatible, and why in the documentation for each module, I have condensed all that information here.

## Power Adapters (Optional)

Modules get their power from the eurorack power supply. This power comes in a ribbon cable with +12v, +5v, -12v, and ground on different wires. If you want, you can use some header pins to plug that power directly into your module and it should work.

However, I recommend using an adapter: the [Power Brick form Otto's DIY](https://ottosdiy.com/powerbrick---hardware) ($6). This little adapter board breaks out the power connection while protecting your module and the rest of your rack. Basically, it makes it so that if you make a mistake (or if I made a mistake in my design), your rack won't get fried.

Also, the Power Brick reduces noise from the power supply. I don't have any noise-reducing circuitry in my designs (like bypass capacitors) because I'm assuming that the power is coming from an Otto's Power Brick. Eventually, I'll probably incorporate that stuff into my designs in an optional way.

Otto's also makes some protoboard which can be used as both faceplates and circuitboards. I don't use it personally but if you like the look you could build your modules in that.

## Arduinos / Microcontrollers

> TLDR: use an Arduino Nano or Teensy 4 depending on the project

The heart of most of my modules is a tiny computer called a Microcontroller. Some people are snobby about not wanting digital components in their synthesizers, but the benefit for DIY is that most of the logic can be stored in code which can be installed with a single click instead of in a complicated circuit that you would have to re-construct by hand. You might be surprised by how many Eurorack modules are partially digital these days, anyway.

I use [Arduinos](https://www.arduino.cc/) for these Microcontrollers because they are pretty cheap, easy to program and solder, and widely available with lots of good documentation. Arduino is a company that manufactures microcontrollers but it is also an open software and hardware standard that allows other companies to manufacture compatible boards. There are [a lot](https://en.wikipedia.org/wiki/List_of_Arduino_boards_and_compatible_systems) of different boards that are **_mostly_** source-compatible but with some differences.

The code in this repository should be able to be deployed on any Arduino-compatible board. But, if you use a different board than me, the form factor and pin layout may be different. This might include which pins are attached to built-in hardware circuits (i.e. which ones can receive interrupts, perform serial and I2C communications, etc.) So which boards do I use?

### Arduino Nano

For anything that doesn't involve audio processing, I use an [Arduino Nano v3](https://store.arduino.cc/usa/arduino-nano). The Nano is very limited in its processing speed and memory but is otherwise great in pretty much every way (small, simple, cheap). You can buy a genuine Nano from Arduino [here](https://store.arduino.cc/usa/arduino-nano) for about $20. But, you can also get cheap clones of them by companies like Longruner ([here](https://www.amazon.com/gp/product/B01MSYWE6B/)) for as little as $3. These are the ones I use and they have worked great for me. The only hiccup is that some off-brand versions use a different USB chip (the WCH 340) and you will need to [install a driver](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all) for it to be able to talk to your computer. Also, you might need to pick the "Old Bootloader" option in the Arduino IDE when deploying.

### Teensy 4.0

For modules that need to do a lot of high-speed processing, I use the [Teensy 4.0](https://www.pjrc.com/store/teensy40.html). The teensy is a bit more expensive (again $20 but with no cheaper options) but it is blazingly fast (about 37x faster clock speed than the Arduino plus more bits, more memory, etc.). It's honestly probably overkill (there are lots of professional Eurorack modules running digital audio off of ARM M0's or M4's instead of the Teensy's powerful M7) but it's nice to not have to worry about it.

To program it, you'll need to install the [Teensyduino add-on](https://www.pjrc.com/teensy/td_download.html) for Arduino IDE, but it's super easy and works fine.

## Generic Components 

> These are all basically interchangeable and you can buy them anywhere.

### Resistors, capacitors, LEDs, wires

I highly recommend that you buy kits/sets of these with a bunch of different values/colors. You can find them insanely cheap on AliExpress but in my experience they can take upwards of a month to ship, so you can also look on Amazon or a local store.

For resistors, don't worry too much about the exact value. A value that's pretty close should be good enough in most circuits, especially if you change all the resistors uniformly.

### Transistors

For transistors, I use 2N3906-APCT-ND and 2N3904-APCT-ND because someone on the internet said they were good and they're not too expensive, but use whatever you want. It probably doesn't matter.

### Headers

Male/female post headers allow you to connect stacked circuit boards to each other and to make removable sockets for Arduinos. Just buy a bunch and cut them down to size with wire cutters. E.g. from [here](https://www.amazon.com/gp/product/B01MQ48T2V).

2x8 male headders (or 2x5 if you have the right ribbon cables) let you connect to the eurorack power supply. You could make these out of two rows of basic male headders but I highly recommend you just buy some shrouded headers so no one accidentally plugs in your module upside down and fries everything. I don't build in any protection for that. You can get them e.g. form [here](https://www.amazon.com/uxcell-16-Pin-Straight-Shrouded-Connector/dp/B01N8XTFB5) (or anywhere).

## Buttons

I use MCIGICM 8mm momentary switches like [these](https://www.amazon.com/gp/product/B07XXLHLT6) for most buttons and PB11 8mm Momentary push button like [this](https://www.ebay.com/itm/5Pcs-Round-PB11-Momentary-8mm-Push-Button-Switch-With-Led-Light-SPST/184339359243) for illuminated ones. But, buttons seem to be a little less standardized and harder to find than other components so I make all my PCBs with holes to attach panel-mount buttons with wires instead of using PCB-mount ones.

## Knobs, Potentiometers, and Rotary encoders

> TLDR: buy the pots/encoders from the bolded links below. Get some knobs you like but make sure your knobs fit your pots

When you see a knob on a module, it's either a potentiometer or rotary encoder. Potentiometers are analog. They are essentially just a variable resistor. They are usually smooth/continuous and have a limited rotation range. They have 3 pins, plus sometimes two anchoring lugs. Potentiometers are used for most of the parameter adjustments on modules. Rotary encoders are digital. They don't encode a specific position but rather each change in rotation. They are usually stepped/"clicky" and often have a built-in push button. They have 5 pins if they have the push-button plus two anchoring lugs. Rotary encoders are usually used for menu navigation.

In addition to their active power+data pins, both rotary encoders and potentiometers usually have two extra, thicker pins on their sides as well as a small tab on their face to help anchor them in place. Ideally these would be anchored into the PCB and faceplate, respectively, to reduce stress on the other solder joints. Additionally, it is a good idea to ground the lugs. But, in DIY contexts it is often necessary to clip of these extra connectors.

###  Potentiometers

Potentiometers all have a resistance value like 10k or 50k. This is because they internally work like a pair of resistors and turning the knob changes the ratio between those resistors, but the total resistance stays equal to the printed value. For applications with Arduinos, like most of the projects here, the value really does not matter at all since the Arduino is just reading the ratio as a voltage divider. Too low of a value would just be wasting power while a very high value might get slightly less accurate readings. 10k seems to be the go-to value but they were sold out of 10k's when I bought mine so I got 50k's and they work just fine.

You can get kits of potentiometers of all different resistance values very cheaply. However, most of these are a round, panel-mount design that won't fit into a eurorack PCB very well. If you want to use those, you'll just have to mount all your panel components in your faceplate and then connect them by wires to the PCB or perfboard. Square, PCB-mount potentiometers (like the ones used in most Eurorack modules) are harder to find and can be more expensive.
**You can get them from [Modular Addict here](https://modularaddict.com/9mm-t18-vertical-potentiometers)**. Any Alpha potentiometers should work as well, although they can be a bit more expensive.
 
### Rotary encoders

**I bought my rotary encoders [here](https://www.amazon.com/Cylewet-Encoder-Digital-Potentiometer-Arduino/dp/B07DM2YMT4) (Clyewet CTY1100)** but you can pick them up from a bunch of places, like [Small Bear Electronics](http://smallbear-electronics.mybigcommerce.com). If you have a commercial eurorack module with potentiometers or encoders you like, just google the part number printed on those parts.

### Knobs

On their own, encoders and potentiometers are just bare metal rods so you will probably want to put some kind of knob cap on them. Some kits will come with matching knobs but you can find them anywhere online. **Just make sure that your knobs match your potentiometers.** Potentiometers (and rotary encoders) seem to come in three main flavors: (1) "knurled and split" shafts which are measured in terms of the number of teeth, usually 18 (18T), (2) D-shafts which are smooth round with one flat side, usually 1/4in or 6mm, or (3) Smooth shafts where the knob is attached with a screw (also usually 1/4in). You should be able to get most caps and most potentiometers in any flavor. I think D-shaft is a little more common in eurorack but my first potentiometers were knurled so I've stayed with that to be compatible.

[Modular Addict](https://modularaddict.com/parts/knobs) and [Thonk](https://www.thonk.co.uk/product-category/parts/knobs/) have some really nice looking knobs, but you have to buy them individually and so they are relatively pricey. Personally, I'm currently using [these knobs](https://www.amazon.com/gp/product/B073BCR8T6) in my modules. They have a pretty cheep plasticy feel but I really like the design and colors, and they are dirt cheep.

For tight spots, you can also buy [trim pots](https://modularaddict.com/parts/potentiometers-3/9mm-tall-trimmer-potentiometers) that are just skinny rods with no knob required.

## Jacks

> TLDR: [Buy them here](https://reverb.com/item/16036916-thonk-50-pack-3-5mm-jack-sockets-thonkiconn-with-knurled-nuts)

All external connections in eurorack are made using 3.5mm jacks. These are basically like normal "headphone jacks" except they will probably have a different number of channels and different voltage levels running through them.

As with potentiometers, you can get jacks super cheaply, and they will work, but they won't be the PCB-mount kind that is needed to mount the circuit board neatly below the faceplate without a nest of wires.

Aside from their form factor, their are two attributes of a jack that matters: number of channels and switched/not switched.

All Eurorack connections are mono (i.e. carry a single channel of data). You can use stereo or even multi-channel jacks if you want, it's just not necessary and might have a slightly less smooth feel when plugging in the jack.

Normally, a mono jack would only have two pins -- a signal and a ground. A switched jack has an additional pin that does nothing when a plug is inserted but is connected to the signal pin when the jack is empty. On an input jack, this is usually used to short the signal to ground to reduce static or noise when the plug is removed. It also allows for "normalled" or default connections. This is usually not necessary, but most mono jacks I could find actually are switched so my designs are assuming a 3-pin mono jack, even if the switch pin is never used.

In terms of specific jacks, I see a lot of modules using the PJ301BM or PJ301CM, but the flat pins on those jacks mean they couldn't fit in a perfboard design. So, I use the THONKICONN (PJ301M-12). You can buy them from [Thonk](https://www.thonk.co.uk/shop/3-5mm-jacks/) or [Reverb](https://reverb.com/item/16036916-thonk-50-pack-3-5mm-jack-sockets-thonkiconn-with-knurled-nuts). They are a little pricier than other jacks, but just get a bag of 50 of them for $30 and then never worry about it again.

## Switches

When I use switches in my projects, I use the Taiway Sub-Mini SPDT's from [Love My Switches](https://lovemyswitches.com/taiway-sub-mini-spdt-on-on-switch-pcb-mount-long-shaft/) -- both the ON/ON's (two position) and the ON/OFF/ON's (three position). Just make sure you get "PCB mount" so they can go into a PCB or proto board. Any other breadboard-friendly switch should work fine (Like [this one from Adafruit](https://www.adafruit.com/product/805)), just make sure to cut the correspondingly shaped hole in the faceplate.

## IC chips

I try to keep as much of the logic of the module inside the microcontroller as possible, but I still occasionally need to use other integrated circuit (IC) chips (e.g. DACs to create analog output, op-amps to boost signal, and external drivers when the Arduino doesn't have enough output pins). In these cases, I have listed exact part numbers in the description of the module. Websites like [digikey](https://www.digikey.com/) or [mouser](https://www.mouser.com/) should have the part. As long as the numbers match, you're good.

I have put some thought into which DACs/op-amps/etc are best and I might write about my thoughts and some alternatives at some point, but for now just use the same parts I do unless you want to experiment.

### Surface-Mount DACs

In almost every case, I have used large, "breadboard sized", though-hole parts that are easy to solder. But, in one case, I was not able to find a viable though-hole option. For audio quality DACs, you will need to get a surface-mount part. These parts are much smaller than the others and a bit harder to solder. If you are working on perfboard, you will need to get an adapter or "breakout" plate to solder it to that can, in turn, be slotted into the perfboard. Let me know if anyone finds a viable alternative.

## Perfboard / PCBs

For almost every module, you will need some substrate to solder the components into. I have tried to make both a PCB layout and a perfboard layout for each module.

### PCBs

In a PCB, all the circuitry is printed on the board and you just need to solder the components in. You can upload a schematic file from this repository to any number of online PCB-printing services. [pcbway.com](https://www.pcbway.com/orderonline.aspx) is the cheapest option I have found so far. You can also etch them yourself if you're really ambitious.

Using PCBs is a little more expensive (you might pay upwards of $20 for a print) but it is much less work and makes much cleaner modules than doing it by hand. Most websites seem to have special offers for first-time prints or very simple boards (which mine are) where you are basically only paying for shipping. Additionally, you usually get 5-10 boards for your $20-$30, so if you plan on making multiples or sharing with a friend it is a very good deal.

I deliberately keep my PCBs to below 100mmx100mm when I can, which seems to be the cutoff for cheap printing for a lot of sights. For [pcbway](https://www.pcbway.com/orderonline.aspx) in particular, you can use all the default settings (just change the color) and get 5 boards for $5.

### Perfboard

If you don't want to wait for boards to be printed or want to keep costs to a minimum, I also release perfboard schematics which allow you to build the circuit out of wires or a generic grid board. I use perfboard (i.e. pad-per-hole) as opposed to stripboard or other breadboard-layout protoboard because I found that, in order to make the modules as compact as possible, I ended up cutting more traces than I used. But, if you prefer stripboard and want to make a different (bigger) layout, it shouldn't be hard to do.

Finding good perfboard of the right size has actually been much harder than I anticpated. Eurorack circuit boards can be up to about 4.5in tall, and I use all of that height for the circuit in some modules, while the width is different for every module. Ideally I would get very large sheet of perfboard that can be easily cut to size, but I haven't been able to find something like that. Let me know if anyone finds one.

Also, perfboard can be surprisingly expensive. If I ever find a source that is a little cheaper and works well I will link to it here.

## Faceplates

You can make faceplates out of just about anything. I will add SVG stencils for the faceplates for each module. You could upload these to an aluminum cutting service, or use them as a stencil to drill and cut a plate out of aluminum, acrylic, wood, cardboard, or anything else you want. You could also 3d-print plastic faceplates from those designs. I don't use the faceplate as a ground in any of my modules so you can use something non-conductive if you want. (Although, I have heard some people say that potentiometers work better if their casing is grounded so feel free to do that if you want.)

If you want to hand-drill aluminum, these sheets seem pretty good: [K&S 0.0641" 4"x10"](https://www.amazon.com/gp/product/B004AFAZNS). Modules are exactly 5in high, so you can cut the 10-inch panels in half for 240hp worth of modules for <$20. (You'll need a saw or angle grinder)

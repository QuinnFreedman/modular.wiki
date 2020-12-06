The assembly process is very similar for most modules, so I will describe the general procedure here. Specific information for each module can found in the `README.md` file in the directory containing that module's code and schematics.

## What you will need

For a detailed list and discussion of the components you will need, see the [components](Components) page. Module-specific components may also be listed in the module's `README` file.

In addition to the components listed above, you will need a soldering iron and some solder. It may also be useful to have a multimeter to check your work and a solder wick to fix your mistakes.

## Soldering

All the components of the module will be held together with solder. If you are a synth DIY veteran, you probably are very comfortable with this. If you have never soldered before, it might seem scary but don't worry! It's very easy and you will learn quickly. There are numerous videos on YouTube showing you how to do it. It first, your solder joints might look a little ugly but they should still work fine and it is very unlikely that you will damage any components in the process.

I will add links here to learning resources if I find any that I particularly like.

Make sure that your space is well ventilated (or use a fume extractor) and make sure to wash your hands and table afterward if you are using led solder.

## Hardware Assembly

### Faceplate

I recommend that you make your faceplate first so that you can line up and mount all your components before soldering. This ensures that the whole module fits together much more smoothly.

There is an SVG image file in each module's directory in this repository, containing my design for a faceplate. You can print this out and use it as a stencil for marking and drilling a sheet of aluminum (or other material), or you can upload it to a website which will do the fabrication for you.

If you open up the SVG file, you will see that there are separate layers for the cut-out parts and the surface decoration. You can separate these layers if you want to use a cutting or etching service or add your own personal touch.

If you print a stencil, make sure that it is 128.5mm (just over 5 inches) tall. If it is not, that is an indication that the scale was messed up in the printing and so all the spaces between components won't match the PCB.

See [Components](Components#Faceplates) for more.

### PCB

I recommend you use a PCB (printed circuit board) as it will make assembly a lot easier. In each module folder in this repository there is a [Fritzing](fritzing.org) file which contains schematics for both the PCB and stripboard versions of the circuit. You can open that file in Fritzing and export those schematics into any format you need. You should also find zipped Gerber files for each module.

You can upload these files to a website like [pcbway.com](https://www.pcbway.com/orderonline.aspx) which will print your boards relatively cheaply and send them to you.

If you don't want to print PCBs, you can use perfboard. All the other instructions will be the same but you will also need to run wires where the traces would go on the PCB, as indicated by the Fritzing schematic.


### Assembly

There is no special trick to this. Put each component into the PCB in the location indicated by the silkscreen on the PCB and the schematic diagram, and then solder them in from the back.

It's general recommend to start will the smallest pieces (i.e. resistors) and work up to the tallest components (like potentiometers). This makes it easier to lay the board flat on its back for soldering.

The one slight complication is that in my designs I sometimes put the legs of multiple components into a single hole. This means you have to do less soldering but you have to plan ahead a little bit so you don't solder that hole until both components are in. If you do, remove that solder with a wick or just heat it up enough to slide the other leg in.

When you are soldering components

I often use male/female post headers to attatch boards to eachother in a removeable way. When soldering these, it is best to assemble both sides together before soldering so that you can make sure they mine up. This will also help hold the headers in place. Similarly, when you solder on the headers that will hold the arduino, it is easiest to put the arduno in them and then solder them on as one unit.

### Checking for errors

When I assemble my modules, I barely ever double check for errors because my designs are simple and my components are cheap. But, if you are paranoid about making a mistake in assembly and breaking your module, you can use a multimeter to check for shorts BEFORE plugging in the module for the first time.

Set the meter to continuity or resistance mode and touch the probes to each combination of the power pins (ground and +5v, and -12v and +12v if they are present). None of these pins should be shorted to each other.

Also, none of the audio/CV inputs/outputs should be shorted directly to ground when a cable is plugged in (although some of them may be connected to ground through a resistor). Plug in a cable to each jack and check for shorts between the shank of the cable (aka the collar or ring -- the non-tip part) and the tip, or between the shank and the power pins.

If you really want to be thorough, you can look in the code for each module, in the main file (called the name of the module). In the `setup` function, each Arduino pin that has its mode set to `OUTPUT` should **not** be shorted to ground. Many of the pins marked `INPUT` *will* be tied to ground or power.

## Software

If the project you are assembling involves an Arduino, then you will need to load the right program onto that Arduino in order for the module to work.

### Setup the Arduino IDE

* Download the Arduino IDE from [Arduino](www.arduino.cc/en/main/software). The latest version of the IDE should be fine, but if you run in to trouble you can look at the `requirements.txt` folder for the module you are building or the *Requirements* section of the `README` to see which version of the IDE that module was tested on.
* Plug the Arduino into the computer via USB. Make sure it's sitting on something non conductive or in a breadboard so the pins don't short together.
    * *Note: don't plug the Arduino into USB at the same time it is connected to your case power via the module. I've never had a problem with this but theoretically it could damage something.*
* In the Arduino IDE, go to **Tools > Board** and pick the board you are using (e.g. Arduino Nano).
    * If you are using a Teensy, you will need to install the [Teensyduino add-on](https://www.pjrc.com/teensy/td_download.html) first in order for Teensy 4.0 to show up. A small window with a Teensy picture should pop up, but you don't need to do anything with it.
* In the Arduino IDE, go to **Tools > Port** to pick which USB port your Arduino is plugged into. If you are lucky, the IDE will have detected your board and one of the ports will have your board name next to it. Pick that one. If not, you might need to try a few. It's usually a good bet to start with the highest numbered port.
* If you are using old or third party Arduino Nanos, you might have to pick **Old Bootloader** under **Tools > Programmer**.
* To test that everything is working, go to **File > Examples > Blink**. This will load some code into the IDE ([this tutorial](https://www.arduino.cc/en/Tutorial/Blink) gives some more info). Then click the **Upload** button (arrow in a circle in the upper left of the window). Some red text should appear at the bottom of the window to say that everything was successful. The little LED on the Arduino should start blinking. If there are any errors in the text output or if the LED doesn't blink, stop here and fix the problems before continuing. Arduinos and the Arduino IDE are popular and well documented. There should be tutorials and support online for any problem you run into.

### Building the Project

* Download this project ([GitHub](https://github.com/QuinnFreedman/modular)).
    * If you are comfortable using git, just git clone this repo.
    * If not, go [here](https://github.com/QuinnFreedman/modular) and click on the green **Clone** button in the upper right. Then, click **Download ZIP** in the dropdown menu. Extract this ZIP file somewhere on your computer.
* Go to the folder containing the module you want to build (either on GitHub or in the files you downloaded) and look at the `README` file. There should be a section called **Requirements**. If it mentions an libraries, you will need to install those in the Arduino IDE.
    * To install a library, go to **Tools > Manage Libraries** and search for the library you need. Select the version that is mentioned in the `README` and click **Install**.
* In the IDE, click **File > Open...** and pick the project you want to build. In the project folder, there should be a `.ino`file with the same name as the project. That's what you want to open.
* With the Arduino plugged in and the correct port and board selected, click **Upload** as before.
* In most projects there are some options that can be configured (or need to be configured) by changing the definitions at the beginning of the code. See the specific `README` for more details.

The assembly process is very similar for most modules, so I will describe the general procedure here. Specific information for each module can found in the `README.md` file in the directory containing that module's code and schematics.

## What you will need

For a detailed list and discussion of the components you will need, see the [components](Components) page. Module-specific components may also be listed in the module's `README` file.

In addition to the components listed above, you will need a soldering iron and some solder. It may also be useful to have a multimeter to check your work and a solder wick to fix your mistakes.

## Soldering

All the components of the module will be held together with solder. If you are a synth DIY veteran, you probably are very comfortable with this. If you have never soldered before, it might seem scary but don't worry! It's very easy and you will learn quickly. There are numerous videos on YouTube showing you how to do it. At first, your solder joints might look a little ugly but they should still work fine and it is very unlikely that you will damage any components in the process.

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

I recommend you use a PCB (printed circuit board) as it will make assembly a lot easier. In the `Hardware/PCB` folder of each module in this repository there are one or more zipped Gerber files. You can upload these files to a website like [pcbway.com](https://www.pcbway.com/orderonline.aspx) which will print your boards relatively cheaply and send them to you.

If you don't want to print PCBs, you can also build the modules on stripboard. My initial goal was to provide both PCB and stripboard layouts for each module, but I have given up maintaining those for now. If you want to use stripboard, you will have to refer to the circuit schematic and spend a bit of time planning out the layout. If you find a stripboard layout that seems good, feel free to contribute it back to this project in a [pull request](https://github.com/QuinnFreedman/modular/pulls).


### Assembly

There is no special trick to this. Put each component into the PCB in the location indicated by the silkscreen, and then solder them in from the back. Refer to the README file for each module to know what goes where.

It's general recommend to start will the smallest pieces (i.e. resistors) and work up to the tallest components (like potentiometers). This makes it easier to lay the board flat on its back for soldering. Before soldering any panel components (like jacks, potentiometers, and switches) I recommend assembling the whole module and screwing them firmly onto the faceplate. That way, you know you are soldering them at the right angle.

I often use single row male/female headers to attach boards to each other in a removable way. When soldering these, it is best to assemble both sides together before soldering so that you can make sure they line up. This will also help hold the headers in place. Similarly, when you solder on the headers that will hold the Arduino, it is easiest to put the Arduino in them and then solder them on as one unit.

### Checking for errors

Once you have assembled the module, you can just plug it straight into your rack. But, if you have made a mistake in assembly it is possible that you could have a short circuit which could potentially harm your power supply. If you are worried about it, you can test for this with a multimeter.

Set the meter to continuity or resistance mode and touch the probes to each combination of the power pins (ground, +5v, -12v and +12v). None of these pins should be shorted to each other.

Also, none of the audio/CV inputs/outputs should be shorted directly to ground (or power) when a cable is plugged in (although some of them may be connected to ground through a resistor, and some may be "normaled" to ground when a cable is disconnected). Plug in a cable to each jack and check for shorts between the shank of the cable (aka the collar or ring -- the non-tip part) and the tip, or between the tip and the power pins.

## Software

If the project you are assembling involves an Arduino, then you will need to load the right program onto that Arduino in order for the module to work.

### Setup the Arduino IDE

* Download the Arduino IDE from [Arduino](www.arduino.cc/en/main/software). The latest version of the IDE should be fine, but if you run in to trouble you can look at the the *Requirements* section of the `README` to see which version of the IDE that module was tested on.
* Plug the Arduino into the computer via USB. Make sure it's sitting on something non conductive or in a breadboard so the pins don't short together.
    * *Note: don't plug the Arduino into USB at the same time it is connected to your case power via the module. I've never had a problem with this but theoretically it could damage something.*
* In the Arduino IDE, go to **Tools > Board** and pick the board you are using (e.g. Arduino Nano).<!--    * If you are using a Teensy, you will need to install the [Teensyduino add-on](https://www.pjrc.com/teensy/td_download.html) first in order for Teensy 4.0 to show up. A small window with a Teensy picture should pop up, but you don't need to do anything with it.-->
* In the Arduino IDE, go to **Tools > Port** to pick which USB port your Arduino is plugged into. If you are lucky, the IDE will have detected your board and one of the ports will have your board name next to it. Pick that one. If not, you might need to try a few. It's usually a good bet to start with the highest numbered port.
* If you are using old or third party Arduino Nanos, you might have to pick **Old Bootloader** under **Tools > Programmer**.
* To test that everything is working, go to **File > Examples > Blink**. This will load some code into the IDE ([this tutorial](https://www.arduino.cc/en/Tutorial/Blink) gives some more info). Then click the **Upload** button (arrow in a circle in the upper left of the window). Some red text should appear at the bottom of the window to say that everything was successful. The little LED on the Arduino should start blinking. If there are any errors in the text output or if the LED doesn't blink, stop here and fix the problems before continuing. Arduinos and the Arduino IDE are popular and well documented. There should be tutorials and support online for any problem you run into.

### Building the Project

* Download this project ([GitHub](https://github.com/QuinnFreedman/modular)).
    * If you are comfortable using git, just git clone this repo.
    * If not, go [here](https://github.com/QuinnFreedman/modular) and click on the green **Clone** button in the upper right. Then, click **Download ZIP** in the dropdown menu. Extract this ZIP file somewhere on your computer.
* Go to the folder containing the module you want to build (either on GitHub or in the files you downloaded) and look at the `README` file. There should be a section called **Requirements**. If it mentions an libraries, you will need to install those in the Arduino IDE.
    * To install a library, go to **Tools > Manage Libraries** and search for the library you need. Select the version that is mentioned in the `README` and click **Install**.
* In the IDE, click **File > Open...** and pick the project you want to build. In the project folder, there should be a `.ino`file with the same name as the module in the module folder. That's what you want to open.
* With the Arduino plugged in and the correct port and board selected, click **Upload** as before.
* In most projects there are some options that can be configured by changing the definitions at the beginning of the code. See the specific `README` for more details.

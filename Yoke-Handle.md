
The Yoke handle is based on Cadet 2.0 from Thingiverse [see here](https://www.thingiverse.com/thing:4884092). However slightly remixed so that the mounting works with a 25 mm carbon tube. Also the hat fix plate now has insets for 3 mm brass melt-in threads instead of 2.5 mm. The base has been reworked for increased strength.

## Yoke tube wiring
The wiring from the Yoke circuit board through the yoke tube to the main circuit board requires a long cabling with 6 individual wires. I used an old cat5 ethernet (network) cable which contains 8 wires. Try finding an cable that is fairly flexible and soft and has stranded wires, not an ethernet cable for installation which normally is solid core! 
This is just an example. There are many other viable options.

## Yoke controller internal wiring
The wiring internally can be done with hookup wire, an ethernet cable as mentioned above or a ribbon cable. You can even use standard wire with pre crimped pin header connectors (or crimp your own). You can also solder the bare wires directly or use screw terminals:

![Yoke screw terminals](images/yoke-screw-terminals.jpg)

### Wiring ground
All of the components needs to be grounded. The ground wiring can be achieved in two ways:

* **Common ground**. Connect one wire to a GND connection on the yoke PCB and route that one GND wire up to the yoke buttons in one of the handle sides. Now solder a short GND wire (say black) to the GND post on each of the components and then connect all ends of these with that common GND wire, by twisting the together and then soldering and securing with a shrink tube. 
* **Individual ground wiring**. Route one GND wire from each of the components to the yoke board. This is the intended choice by Gagagu with the PCB design that has a lot of GND connections. However, it will require a lot of wires. 

I chose the common ground scheme. Now repeat the process with the other yoke handle side.

### Yoke buttons
The buttons signal post simply needs to be routed to a button input with B<number>. Which button is connected to wich number is not important, but it may be logical to group adjacent buttons to adjacent button numbers. Also remember that one of the connections from the hat component is s button (the top press) and it needs to be routed to a B input as well.
 
### Yoke hat
The yoke hat occupies the **B0 to B3 inputs** and must be routes *specifically* to match the detection programming in the firmware. I.e so that moving the hat up corresponds to joystick action hat up, and not any other direction.

> [!Note]
> Pictures and detailed instructions will be presented here shortly!

### Shortcut prevention
Shrink tube or some other means e.g. electrical tape of insulating the bare metal parts are needed to ensure no electrical shortcuts can occur. Special care has to be taken to the buttons that are placed opposite of each other in the top and bottom of the yoke handle.


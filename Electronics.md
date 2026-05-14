This section is based on the *new* V4 circuit boards graciously contributed by **@PeteDDD**. These feature a new optimized design and also integrates the TCA9548 chip as well as having both SMD and through-hole footprints giving the option to use either one.
 
Please refer to the [*legacy* Electronics section](Electronics_old) if you have the legacy Gagagu version of the circuit boards.

# Main PCB

Schematics in [PDF](https://github.com/barsk/Arduino_FFB_Yoke/tree/main/Electronic/SimInvent_PCBs/Main_Board/schematic-V4-9APR2026.pdf) .

Full KiCad project files [here](https://github.com/barsk/Arduino_FFB_Yoke/tree/main/Electronic/SimInvent_PCBs/Main_Board/).

![Main PCB](images/Electronics/Bare_Boards/main_board.png)
![Main PCB 3D](images/Electronics/Bare_Boards/main_board_3D.png)

## SMD and through-hole footprints

All resistors, capacitors, diodes, and the transistor can be either SMD or THT components.
Similarly, the TCA9548A may be a module or just the SMD chip. Use either the SMD component
or the THT component for each part (not both). You can mix SMD and THT components on the
board if you wish.

The images above features the SMD components option.

Through-hole components, also *with TCA9548 module* (note, older PCB version)<br>
![smd build](images/Electronics/THT_3D_PCB/SimInvent_FFB_Yoke_THT_Build_PCB_Front_Angle_View.jpg)

# NOTES FOR V4 Board
1. Buzzer volume trimmer option: If you don't want to have the ability to adjust the volume
of the buzzer, you can elect not to install the trimmer and instead install a wire jumper where "no
trim" is marked on the board. Trimmer pads can accept long or square format trimmers.<br>
![alt text](images/Electronics/Notes_Images/image1.png)
2. Buzzer enable can be a 2-pin 2.54mm pin header with a jumper cap OR if you do not want the
ability to disconnect the buzzer, can just be a jumper wire.
3. Buzzer pads can accept buzzer with 6mm or 5mm connector spacing. Other pitch sizes may fit with some bending.<br>
![alt text](images/Electronics/Notes_Images/image2.png)
4. D1/D2 is optional but is recommended to protect the transistor from inductive flyback from the
buzzer. (install either D1 THT or D2 SMD)
5. On-board reset button is optional but convenient to have.
6. TCA9548A (I2C mux) cards are available with two different pin strip spacings. That is why there
is a double row of pin pads on one side of the footprint. Use the set that fit your board if you
are using the module instead of the SMD chip. If using the module version, it is recommended,
but not mandatory, that you use a pin socket strip on the board instead of soldering the module
directly to the board.<br>
![alt text](images/Electronics/Notes_Images/image3.png)
7. It is recommended, but not mandatory, that you solder a pin socket strip to the board to plug in
the Pro Micro rather than solder the Pro Micro directly to the board.

## Connectors
A number of different connectors can been used. Pin headers, screw terminals or JST XH headers that has a keyed orientation and is reliable (recommended). Any type of header with a pin pitch of 2.54 can be used. You can even solder directly to the board but it is not recommend since wires can sometimes break from repeated bendings and being able to easily replace them is nice. The drawback of using screw terminals is that wires can become loose. And keeping track of which wires goes in what terminal can be challenging.

## Panel header
The panel header connects to the following:

* Power on LED (5V)
* An "error" LED. It is connected in parallel to the buzzer and has the same signalling as the buzzer. The buzzer is used for signalling both positive and negative feedback with the pitch (frequency) of the sound and the LED cannot fully convey that, so it is recommended that a buzzer is used.
* Calibration button
* Reset button. The boot loader in the Arduino Pro Micro has been a bit iffy at times when uploading the firmware. This might be because the processor is busy sending data on the USB serial port all the time. However, if the microcontroller is resetted **2 times within 8 seconds** the bootloader will initialize and the upload works every time.

> [!Note]
> Minus pin to the "flat side" of the LED.

## Buzzer
The buzzer must have the correct leg to ground (The positive terminal of the buzzer is normally marked with a '+'). I used an Arduino buzzer module. There are many options as long as it is 5V and a passive model. If you use a buzzer rated for higher than 5V the volume may be too low.

## Sparkfun Pro Micro microcontroller
The microcontroller can be soldered to the board directly, but it is recommended to use female pin headers or a socket so it can be removed if faulty.

## TCA9458 I2C multiplexer
The PCB has two options for the TCA9548 I2C multiplexer chip:

* Using a commonly available TCA9548 I2C module and soldering the module directly on the board
* Soldering the surface mounted TCA9548 IC to the U1 position on the board. This option is to be used also if the board is orderered with components placed and mounted by the factory.

# AS5600 magnetic encoder module
Please note that the R1 resistor ***need to be removed (desoldered)*** in order for the module to work with 5V.

![AS5600 module](images/Electronics/as5600-magnetic-angle-sensor-encoder-module-600x600.jpg)

# Roll Patch Panel
The roll patch panel serves to centrally connect all the wiring from the Left and Right IR sensors and the roll encoder of the frame. A common cable is then routed via the cable chain to the main PCB.

![roll patch panel](images/Electronics/Roll_Patch_Panel_3D.jpg)

This is documented further in the [Wiring section](Wiring.md#frame-patch-panel)

# Yoke PCB

If soldering yourself, places the 16 pcs of 0603 size 10K resistors on their positions. The two 74HC165D smd type ICs are placed accordingly.  
![Yoke board](images/Electronics/Bare_Boards/Yoke_Board.jpg)<br>
![Yoke board soldered](images/Electronics/yoke-board-soldered.jpg)

> [!Note]
> Take note of the orientation of the ICs (the dot). 

I soldered the wires from the yoke buttons directly, but consider using connectors here as well for a better result.
![Yoke connector](images/Electronics/yoke-board-wiring.jpg)

## Main cable connector
For the main cable through the yoke tube I would recommend using a connector. A standard pin header (dupont) variant works fine here, JST XH is another option.

> [!Tip]
> Make the slotted hole in the yoke tube where the cable exits just large enough so you can slide this connector through for easy maintenance when needed.

![Yoke connector](images/Electronics/yoke-pcb-connector.jpg)

## Wiring the yoke buttons
Please refer to the [Yoke Controller section](Yoke-Controller) for wiring instructions.


# Legacy Order Process
Gagagu has made a [detailed documentation of the ordering process](Electronics_old.md#gagagu-order-process) of PCBs and mounted components in the legacy version of the Electronics guide. This can be used as a guideline as how to order, but keep in mind that the new boards has different BOMs.

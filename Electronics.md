> [!Note]
> The hardware in the SimInvent FFB Yoke still uses the original Gagagu 2.0 hardware. I.e the same PCBs are used. However the 74HC165N chip (through hole variant) in the main PCB is **not** used. Instead there are jumpers to be used to hotwire and re-purpose some of the connector inputs directly to the GPIO pins. This has three advantages, firstly the code gets less complex without handling a mux, we save some bytes in the Flash ROM for other software features and we improve the speed of the code.
>
>The Yoke PCB is used exactly as in the original project. Note that the ordering process below from Gagagu implies that the SMD (surface mount) components are mounted *by the factory*. This is recommended if you don't happen to have a good soldering knowledge with super small 0603 resistors and ICs. If you want to solder the Yoke board SMD components yourself lookup the Yoke PCB section of the [Parts List](Parts-List#pcb)
>
> The ordering process part of this page is from the original Gagagu repo. [An updated schematic](https://github.com/barsk/Arduino_FFB_Yoke/Electronic/EasyEDA/Schematic_FFB_Arduino_Yoke_2.1_ProMicro.pdf) for the Main PCB replaces the old where the 74HC165N through-hole component *must* be left out on the Main PCB. Also the TCA9548 I2C module uses the SDA and SCL pins which used to be pitch encoder connector input. *The roll encoder connector is unused*, except for the VCC and GND pins used for power to the pitch encoder.

# Schematics

See all EasyEDA Schematic and Gerber files [here](https://github.com/barsk/Arduino_FFB_Yoke/Electronic/EasyEDA)


# Main PCB
![Main PCB](images/Electronics/Arduino_Yoke_2.0_ProMicro_Breadboard.svg)

The required jumper wires are placed like this
![Main board with jumpers](images/Electronics/main-pcb-with%20jumpers.jpg)

The microcontroller can be soldered with pin headers directly to the board, I would however recommend using female pin headers or as in picture a socket for easy removal.

As can be seen from my example a mix of different connectors has been used. You can even solder directly to the board, I do not recommend that as cables can sometimes break (with moving parts) and to be able to easily replace them is nice. The drawback of using screw terminals is that wires can become loose. And keeping track of which wires goes in what terminal can be challenging.

The rest of the components are placed and soldered. The LED (not required) is placed with the flat side and short leg to GND. The buzzer also must have the correct leg to ground. The PCB has a pretty narrow pitch for the component, but it is fine to bend the legs a bit to make it fit. I used an Arduino buzzer module. Thre are many options as long is it is 5V and a passive model.
The transistor is placed according to the layout indications.

## Microcontroller reset button
The boot loader in the Pro Micro has been a bit iffy at times when uploading the firmware. It will simply not work sometimes. However if the microcontroller's RESET and GND pins are **shorted 2 times within 8 seconds** the bootloader will initialize and the upload works every time! In fact I think this may be the cause of several stories of "bricked" microcontrollers. Aa cause may be that we have the Serial port running which blocks the bootloader process? 

If this happens, just solder a wire to the RST and GND pins of the Micro Pro with a button. For this I have an extra hole in the back of the casing where the Reset button goes.
![Reset button](images/Electronics/reset-button.jpg)

# Yoke PCB

The PCB (if soldering yourself) places the 16 0603 size 10K resistors on their places. The two 74HC165D smd type ICs are placed acccordingly. 
![Yoke board](images/Electronics/yoke-board-soldered.jpg)

> [!Note]
> Take note of the orientation of the ICs (the dot). 

I soldered the wires from the yoke buttons directly, but consider using connectors here as well for a better result.
![Yoke connector](images/Electronics/yoke-board-wiring.jpg)

## Main cable connector
For the main cable through the yoke tube I would absolutely recommend using a connector. A pin header variant works fine here.

> [!Tip]
> Make the slotted hole in the yoke tube where the cable exits just large enough so you can slide this connector through for easy maintenance when needed.

![Yoke connector](images/Electronics/yoke-pcb-connector.jpg)

## Wiring the yoke buttons
Please refer to the [Yoke handle section](Yoke-Handle) for how top wire all up!


# Gagagu Order Process
I have ordered my board on [JLCPCB](https://jlcpcb.com/) but you can order your PCB's from where you want. The main board was ordered without assemby, only the yoke board is party assembled, only smd parts (resistors and ICs).

Sign in into the site and click to "order now". Add the gerber file Gerber_FFB_Arduino_Yoke_2.0_ProMicro_PCB.zip from this GitHub repository to it.
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_01.png)

The File will be uploaded.
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_02.png)

I prefere to use blue boards so i had swiched to blue. You can use every color you want.
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_03.png)

Click "SAVE TO CARD" to add this board to the basket.
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_04.png)

Upload the "Gerber_FFB_Arduino_Yoke_2.0_YokeBoard_PCB.zip" file for the YokeBoard to a new order and switch to blue color (if you like).
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_05.png)

Enable "PCB Assembly"
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_06.png)

Leave all settings as they are and click to "NEXT".
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_07.png)

A board preview is shown. Click to "NEXT".
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_08.png)

Add (upload) the Bom File "BOM_FFB_Arduino_Yoke_2.0_YokeBoard.csv"
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_09.png)

Add (upload) the CPLFile "PickAndPlace_PCB_FFB_Arduino_Yoke_2.0"
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_10.png)

Click to "Process BOM & CPL"
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_11.png)

All added parts are shown. This are only the IC's and Resistors. Klick to "NEXT"
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_12.png)

A preview will be shown. Click to "NEXT"
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_13.png)

You have to add an product description. I have choosed "other" and "hobby". Click to "SAVE TO CARD".
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_14.png)

Finish. The rest, payment and delivery is up to you and depends on you favorites and country.
![](https://github.com/barsk/Arduino_FFB_Yoke/Images/PCB_Order/Order_15.png)

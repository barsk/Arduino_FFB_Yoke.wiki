> [!Note]
> The hardware in the SimInvent FFB Yoke still uses the original Gagagu 2.0 hardware. I.e the same PCBs are used. However the 74HC165N chip (through hole variant) in the main PCB is **not** used and it should **not** be soldered in place. Instead there are jumpers to be used to hotwire and re-purpose some of the connector inputs directly to the GPIO pins. This has three advantages, firstly the code gets less complex without handling a mux, we save some bytes in the Flash ROM for other software features and we improve the speed of the code.
>
>The Yoke PCB is used exactly as in the original project. Note that the ordering process below from Gagagu implies that the SMD (surface mount) components are mounted by the factory. This is recommended if you don't happen to have a good soldering knowledge with 0603 resistors and ICs. In case you want to solder the Yoke board SMD components yourself lookup the Yoke PCB section of the [Part List](Part-List#pcb)

## Schematic from EasyEDA
> [!Important]
> The following parts of this page is from the original Gagagu repo. **This will be updated ASAP** with regard to the use of AS5600 encoders and that the 74HC165N through-hole component should be left out on the Main PCB.<br>
> However, the ordering process is still valid.

See all EasyEDA Schematic Files (include Gerber) [here](https://github.com/gagagu/Arduino_FFB_Yoke/tree/main/Electronic/EasyEDA)
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Electronic/EasyEDA/Schematic_FFB_Arduino_Yoke_1.3_Micro.png)
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Electronic/EasyEDA/PCB_PCB_FFB_Arduino_Yoke_1.3_Micro_Label_Layer.jpg)

## Hardware 2.0 with PCB Board 2.0
This Image as PDF file [here](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Electronic/Overview/Yoke-Schematic_2.0_Hardware_with_2.0.0_Board.pdf)
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Electronic/Overview/Yoke-Schematic_2.0_Hardware_with_2.0.0_Board.jpg)


## PCB
I (Gagagu) have ordered my board on [JLCPCB](https://jlcpcb.com/) but you can order your PCB's from where you want. The main board was ordered without assemby, only the yoke board is party assembled, only smd parts (resistors and ICs).

Electronic Files [here](https://github.com/gagagu/Arduino_FFB_Yoke/tree/main/Electronic/EasyEDA)

### My Order Process
Signin into the site and click to "order now". Add the gerber file Gerber_FFB_Arduino_Yoke_2.0_ProMicro_PCB.zip from this GitHub repository to it.
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_01.png)

The File will be uploaded.
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_02.png)

I prefere to use blue boards so i had swiched to blue. You can use every color you want.
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_03.png)

Click "SAVE TO CARD" to add this board to the basket.
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_04.png)

Upload the "Gerber_FFB_Arduino_Yoke_2.0_YokeBoard_PCB.zip" file for the YokeBoard to a new order and switch to blue color (if you like).
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_05.png)

Enable "PCB Assembly"
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_06.png)

Leave all settings as they are and click to "NEXT".
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_07.png)

A board preview is shown. Click to "NEXT".
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_08.png)

Add (upload) the Bom File "BOM_FFB_Arduino_Yoke_2.0_YokeBoard.csv"
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_09.png)

Add (upload) the CPLFile "PickAndPlace_PCB_FFB_Arduino_Yoke_2.0"
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_10.png)

Click to "Process BOM & CPL"
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_11.png)

All added parts are shown. This are only the IC's and Resistors. Klick to "NEXT"
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_12.png)

A preview will be shown. Click to "NEXT"
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_13.png)

You have to add an product description. I have choosed "other" and "hobby". Click to "SAVE TO CARD".
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_14.png)

Finish. The rest, payment and delivery is up to you and depends on you favorites and country.
![](https://github.com/gagagu/Arduino_FFB_Yoke/blob/main/Images/PCB_Order/Order_15.png)

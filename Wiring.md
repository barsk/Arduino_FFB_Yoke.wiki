 # General wiring guidelines

Wiring is among the more demanding parts of the process of building the yoke. The cable lengths may be longer than what you find for ready-made pin header hookup cables usually used in DIY Arduino projects. So you are likely in a position where you need to make your own wiring. This may be of no problem if you have done this before, or may present a challenge. In any case, here are some guidelines of how this may be achieved.

## Glitch warning! Soldering!
Some connections are not recommended to use connectors on at all. These include the AS5600 modules (encoders) and the IR sensors inside the bottom of the frame (the two up/down sensors on the pitch axes are fine). Any glitches on these wires can cause the microprocessor to "crash" and send random impulses to the motors making the yoke "go wild". Just solder these wires directly to the pin or the connector hole! If using a standard hookup connector wire just lift the tab on the housing with a knife or small screwdriver, stick the bare metal part on the pin and solder. Use shrink tube to insulate.

![picture 16](images/4335687e64512070db2da7e5f1ffe5a238da18af29e64f1fb644550ed228557b.jpg)  ![picture 17](images/ff14345c18faa430c3cc3131e3e64a49512692387fa5dfb60849a203ff55ac6a.jpg)  

## Hookup wire
Normal stranded (not solid core) 24 AWG (0.2 mm2) hookup wire can be found on Amazon, AliExpress and others. 

![picture 4](images/image.png)  

Ribbon cable can also be used, for instance in the yoke handle itself, connecting the buttons to the Yoke PCB.

If making your own wiring they can be held together by simply twisting them, using shrink tube or some wire hosing.

## Connectors
In gagagu's orginal project screw terminals in the Main PCB is suggested. This is a valid choice, but I find it a bit fiddly to put all the small wires in the right place, they may come loose and cause shortcuts and if you need to disassemble you must repeat this fiddly procedure again. A better approach is to use mechanically stable connectors which also will hold all the wires grouped together. There is also the choice of skipping connectors altogether and solder the wires into the connector holes directly. The choice is yours.

### Pin headers 
Pin headers with 2.54 mm (0.1") pitch is one choice for the Main PCB. The board is not moving, and the cables coming in can be secured and if this is the case this option is perfectly fine. The wires will then use pin header connectors and make a good connection.

The drawback with these connectors is that they are not mechanically stable and some wiggling will make them become sloppy and easy to glitch! However on the Main PCB board itself these connectors work pretty good. 

![picture 10](images/65f0444997f058ba955d405a20b072c189f26e7e83dcb6b33e485b4dc67690b4.jpg)  

There is also the (best) option to crimp these yourself. Getting ta box of these (dupont) connectors also makes it possible to exchange the connector housing, e.g for the IR sensors that have tree wires. Use a 3P housing and the wires are then lined up in the correct order, easy to connect and disconnect. (image from Amazon)

![picture 14](images/d41cdb392bf14ceb8754591386d230743c1c5cacbb1776e6cab3926da8cf6477.jpg)  

### JST XH 2.54 Connectors
These type of connectors is a great choice, although bulky so they may not fit everywhere. Mechanically stable and durable. However they require crimping, which in turn needs a special tool. If you intend to do more diy projects in the future then this is a very good investment. (image from Amazon)

![picture 11](images/fbf3ebe2f8c65e6c6a533f96d490124875a768cadd28b327ade7a9bb43c8036d.jpg)  

## Crimping connectors
f you plan to do more diy projects you may opt to get a special tool for crimping. The chinese variants are pretty good and not too expensive. Avalilable on Amazon, AliExpress and other places. Just lookup som YT videos of how this is done and you are set. (image from Amazon)

![picture 15](images/7ed4801330f1dc158e06917c9745b2dcb1700707582dfbf62711f2aff89cefae.jpg)  

## Wire bending and breakage
Great care must be taken so that wires are not bent too hard at small radius. The bigger the radius the better. For this reason a chain link was introduced in the design which effectlively makes the cable management a breeze for all cables coming fron the yoke handle and the carriage frame. 

## Motor wire cables
For all 24V cables I used 1.5 mm2 cables often used in the automobile world. These cables are just a bit stiff to position them where you want them and they stay there, but still flexes perfectly. I found I needed no cable chain for these cables.

![picture 18](images/a1ea58158e00f8347aa8aadebc424bcc5cdec1630f3de254e44d9bf2e8b489a1.jpg)  

## Wiring 24V to Power Supply
All 24V cabling uses the same cables as mentioned above.

The termination of the 24V cables to the 24V power supply is done with banana connectors. Make sure to have female plugs on the supply casing and male plugs on the wire coming from the yoke! Make sure the banana connectors is rated for 10A minimum, **not all are!**

![picture 19](images/banana-plugs.jpg)  

### 10A Fuse
Please use a 12/24V 10A fuse on the 24V cabling, and also a fuse (6A?) on the mains voltage side.

### Box for the power supply
A 3D printable power supply box will be presented later.


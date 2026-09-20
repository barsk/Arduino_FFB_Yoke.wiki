3D printed parts are discussed [here](3D-Print).

# Linear bearings 
> [!Note]
> Be careful when handling the MGN12H carriages so the balls don't fall out. This is extremely easy to do if the rails they are mounted on are drawn out. If there is just the slightest misalignment when reinserting the rail, the balls will fly everywhere. If you are unlucky or need to replace some balls, pull the rail out upside down super gently and then pack the steel wire frame and balls with grease. That will keep the balls in place and help replacing missing ones. There should always be a gap in the line of balls of at least one or two balls.

The carriages come  practically dry without grease. Online guides sometimes recommend grease with PTFE or MoS2 additives. These are no good for bearings with rolling balls as the balls will slide and be grinded flat on one side. A standard NLGI 1 or 0 (0 is lighter) grease is recommended, but the specifics are pretty hard to figure out. Going below NLGI 0 (i.e 00 or using oil) will probably mean it will leak away. Brush cutters and trimmers uses NLGI 0 grease in their gearboxes, and that may be a very good otion. Use a syringe with a wide blunt tip to push the grease in. Here is a good video on the cleaning and lubrication of the linear guides: https://www.youtube.com/watch?v=VAqJu8tbPJg

# Frame assembly preparations

First melt in the M4 brass thread inserts. They should be melted in from the opposite side of this pic (topside). The belt clamp holder (on the left of this pic and already mounted) has two M4 threads to melt in. Also 4 inserts need to be melted in for the bearing clamps. Push the inserts so they are recessed just slightly below the surface, say 0.5 mm.

![Brass threads](images/Frame/frame-bottom-view.jpg)

Attach the two IR sensors to the bottom of the frame, *with wiring attached*, as you will not reach this location easily again other than disassembling large parts of the yoke. Solder the wires to make sure no glitching can occur. You have two options. Either make the wires long enough to reach the main PCB, or (**highly recommended**) just reach a frame patch panel (perfboard) to make all connections in a central place and keep the frame wires short and tidy. See the [Wiring](Wiring) section for further information.

![IR sensors](images/Frame/Frame%20IR%20sensors.jpg)
![perfboard](images/Electronics/frame-perfboard.jpg)


# Mounting to the bottom board 
You can use 4.2 mm wood screws to attach items to the board or if using machine screws then secure with standard nuts, or on a wooden board you can use punch in wood nuts. There are many options. It is also possible to CNC route the board. I have the board as a **3D model with threaded holes as a STEP file** that you may use to machine the board in any way you like. However a simple wooden board, 18 mm thick of MDF, plywood or even plain pine is a fully working solution. 

Mounting screw for a simple all-in-one solution. No nuts needed.<br>
![screw](images/mount-screw.jpg)

Punch-in wood nut, for M3 and M4 machine screws<br>
![wood nut](images/wood-nut.webp)

The thickness of the bottom board only matters if you use my casing as-is as that is tailored to that thickness. Any other thickness may be applied with some minor tweaking of the casing.

> [!Note]
> All screws near the edges of the board need to have a hole pre-drilled in a smaller diameter, otherwise the board may splinter!

> [!Tip]
> Not every mount point of the pitch motor mount and pulley *need* to have a screw. I used two screws diagonally on the pulley mount. On the motor mount I used a screw on the position nearest the board corner and one diagonally near the IR sensor. In the other end of the motor only the outer screw near the board edge is needed. Take a look at the pictures below.  

# Mounting frame and rail
The positioning of the rails is critical as it determines the positioning of all other parts. It is also important to position the rails so they are not skewed or misaligned, which will introduce friction and binding. The rails are mounted using **3 mm holes and screws**. The second hole from each end on the rail is the standard mount point, but the other holes work just as fine. Only two screws per rail needed. 

If you are machining the bottom board with a CNC router, then you are all set. Just secure the rails in those holes and all should be perfect. Otherwise follow the steps:

1) Mount the **right side rail only** with 2 carriages to the board with screws. Here you can use the **bracket mount method** described below or the **drill template**. 
2) Lay the left side rail with 2 carriages loosely approximately where it should sit.
3) Now attach the frame to all carriages with screws. The right rail which is already mounted *will align the left rail perfectly*.
4) Make sure the left rail is 28 mm from the front edge, and drill the holes. I suggest using the rail as a drill guide to center the holes perfectly. Just drill through the rail holes.
5) Now secure the left side rail with screws and you end up with hopefully two perfectly aligned rails and no binding.

In case you get it wrong, you may try again as long as there are free holes available.

### The mount bracket positioning method
Position the right rail with help of **two** printed rail mount brackets and a clamp which will help find and hold the perfect position. Make sure the rail front edge (nearest you) is exactly 28 mm from the edge of the board. Drill a 3 mm hole with the rail still in place in hole number two from its top end. Do the same in the number two hole from the back end of the rail. Follow step 4 and 5 above for mounting the frame.

![picture 0](images/510d47580fe0c8d30b1486cffb5ee2a0f3ec3e035ee0fc3c9bcd161be9fd9731.jpg)  

### The drill template positioning method
Print the drawing scale 1:1 and no margins, tape it together with clear tape and verify that it is a correct A3 size. Measure the length of the board and it should be perfectly 400mm otherwise your printer is not printing to scale or is adding margins. Place the drawing on top of your perfectly cut 275x400 mm (wooden) board and fix its position.

Start by placing the **rightmost rail** (the one nearest the pitch belt) according to the drawing on its proper place. Mark where the two holes should be for the rails. Drill the holes with a 3mm drill *through* the rail, using it as a guide. Now secure the rail screws.

> [!Note] Print from these PDFs and not the image below that is not to scale. For the A3 size you need an A3 capable printer!
> * [Full size (A3)](https://github.com/barsk/Arduino_FFB_Yoke/tree/main/Images/PDF/Drill-template-A3.pdf)
> * [Split in 2 x A4](https://github.com/barsk/Arduino_FFB_Yoke/tree/main/Images/PDF/Drill-template-2xA4.pdf)

![picture 1](images/9d14379d00597f1616fd5651a0fdb557614d9150ea63c87a51c87124a31c8690.jpg)  

***Make sure the rails are perfectly parallel with each other with no binding!***

## Mounting other components
You may mark out the components position by the drill template and that should be fine. This especially goes for the PCB standoffs. For the pitch axis motor and pulley components it is possible to do it in another way described below.

The main PCB standoff is secured by having two diagonally placed longer wood screws in any of the holes go through the standoff into the board below. The other standoff pillars are used with some shorter M3 screws to just hold the PCBs. 

> [!Tip]
> It is not necessary to use all the screw holes for the frame to its carriages. The main ones are the ones from the inside corner to the diagonally opposite, plus one extra. So in general I have 2 or 3 except for the carriage nearest the motor mount where I use all 4 holes for extra stability.<br>
> Not every corner in the PCBs needs a screw. Just make sure they sit securely.

If something went wrong you can repeat the process as you have a number of rail holes to mount through. Only two screws are necessary to hold the rail.

![picture 2](images/bb4a0fa5aee7a882a563897fa85c560bc7ac6e344268db3cfc324806d2928de0.jpg)  

## Step 3 - Roll axis assembly
1) Attach the 775 motor bracket with *4 flathead M4 screws*, length about 8-12 mm. These screws need to be low enough to not hit the motor or heatsink above. Belt tensioning is done by positioning the motor bracket ***before*** mounting the motor. So tuning the tension can only be done by removing the motor. Line up the outer side of the bracket about 0.5 mm inside the outer edge of the flat bed it sits on for a position that is likely close to perfect.

2) Attach the heatsink to the motor (careful with not moving the thin casing shell as it is the motor magnet!)

3) Attach motor to the motor bracket.

4) Assemble the 56T pulley assembly with 4 M3x30 socketed hex screws, length can vary 25-35 mm. Glue in the (black) bumper pieces<br>
![picture 4](images/2d6038664b8cd2816bdd2b4f51d498c93d1292bc155542245d6c2a8d0bf39888.jpg)     

5) Prepare the yoke carbon fiber tube for the cabling.  If you have a mill, mill an 8mm slot 20mm long, 20mm from the end of the tube.  If you do not have the use of a mill, you can proceed as follows to drill a 8 mm slotted hole 20 mm long and 20 mm from the end.<br>
![picture 5](images/8bc11cc8ba5a2257426f87a20a188fd12ea5a2addd0ee06b69ac4cd851502973.jpg)<br>
Use a smaller diameter (ca 3 mm) drill first to make some "pilot" holes and then the 8 mm. Drill with high speed and push gently.  Be careful with the carbon dust and use breathing protection, as it is unhealthy to breathe in. Pull the drill while at speed front and back to smooth out the slot, or use a file. 

6) Insert the 4 mm diametrically magnetized magnet to the roll axis magnet mount. Insert the mount into the 25 mm carbon fiber tube. If loose, add a few drops of CA superglue to it. Make sure the magnet is perfectly centered.

7) Slide all components on to the tube (in order):
    1) The 56T pulley
    2) The spacer
    3) Bearing
    4) The Frame Tube Clamp
    5) Bearing
    6) Put the belt on the 56T pulley. It will be hard to fit later as the pulley is so close to the board.
    >
    > [!Tip]
    > Use a 120 sandpaper to *gently* rub the tube surface to make it more abrasive, especially where the clamps are. Do not sand so much that it alters the diameter. Also *gently* sand the inner side of the frame clamp and the 56T pulley. Be careful to NOT sand the tube that extends in front of the 56T pulley as we want that nice and shiny!<br>
Another solution is to use a **mount paste for carbon components on bikes** (also known as "Carbon Fiber Anti-Slip Agent" or "Fiber Grip") that contains small abrasive particles. This paste makes it possible to mount precious carbon handlebars and such with much less torque than what would otherwise be needed, as those lightweight parts are very easy to break. 

8) Position the bearings into their seats and you should have it like this.
![picture 6](images/ed84af145ae6375dfaf87cd58e8557a3ef4198d642e190bdb98aa22e497e44e3.jpg)  

9) Position the rear end of the tube so that the tube ending is flush with the bearing, as in the picture. Don't fix the inner frame clamp yet. 

10) Attach the bearing clamps and the rear encoder bracket with the encoder module. Check that the gap between magnet and encoder chip is about 1.6 mm (the range 0.5 - 3.0 mm, so we aim for middle of that). This means the face of the magnet will be flush with the face of the encoder bracket or just slightly below it. You can check the gap with a feeler gauge to be sure, but eyeballing it is generally sufficient.<br><br>
![picture 7](images/36847a16ccaa6b2afdf6cc4d4a318b6464b0d075c9181d71e61fe88814e0afda.jpg)  

11) Push the frame clamp against the front bearing and secure the inner frame clamp with a M4 screw and nut. Tighten it well! Slippage here will cause slop in pitch travel, and will compromise the accuracy of the roll encoder as it affects the magnet gap.

12) Put the 12T motor pulley into the belt and *simultaneously push both the motor pulley and 56T pulley in *tight* with the frame*. You will now see if the belt tension is right. It should take up the slack, but not be tight! That will only cause friction and bearing wear. If not correct remove the motor and adjust the bracket. 
> [!Important]
> When removing or inserting the motor pulley and belt, always use the technique as above of releasing the hose clamp and sliding the two pulleys *simultaneously* in or out. There will be a lot of side force otherwise if you try to force the motor pulley off with the belt tight.

13) Roll the big 56T pulley back and forth.  This will help center the motor pulley in the correct spot with the belt centered. Now tighten the motor pulley.

14) Make sure the 56T pulley is fully tight to the spacer and bearing and that the centering marker is aligned with the slotted hole in the tube. Now secure the 56T pulley *tightly* with the tube hose clamp (of the type specified in the parts list and shown in the picture below. Just any hose clamp may not work here. We need one that clamps really tightly and evenly). The carbon fiber tube can take surprisingly high loads here, but do take it step by step to be sure.<br>*Note that slippage here may also affect the magnet gap if the pulley moves in the Y-direction.* <br><br>
The picture shows the pulleys and belt halfway inserted.
![pulley insertion](images/Frame/remove%20pulleys%20and%20belt.jpg)

15) Assemble the remaining bits
    * Glue the TPU bumper parts to the belt clamp bottom piece.
    ![bumpers](images/Frame/bumpers.jpg)
    * The two belt clamp pieces are assembled with two M4 x 15-20 mm screws and then attached to the frame wall with M4 x 15 screws and nuts.
    * Attach the chain link anchor part to the top of the frame. Note that you can have it in just one screw and positioned on the side. I found that it was less of an obstacle for the yoke cable that way.<br><br>
![picture 8](images/056a4feb475ed51e2f4c74b666fda97b694365238b6def978875562100824b5a.jpg)  

# Pitch pulley assembly

> [!Note]
> An older version pulley assembly used planetary gears and 30T pullies which added friction and backlash rattle on vibrations effects. The new version uses 14T pulleys on moth motor and idler end and a 720 mm belt. The motor mount to use is now the same as used on roll axis. The pitch motor mount and the belt fastener is updated from the previous design and **must be used** so that the belt alignes correctly in height.

## Pulley assembly
1) Melt in the M4 threads in the two holes in the Pulley L (Left) Mount as seen here.

![Brass threads](images/brass-threads.jpg)

2) Assemble the 14T pulley which is composed of three parts with M3x30 socketed hex screws. **Before** tightening the screws fully insert the pitch axis magnet mount. This acts as a centering piece for the three pulley parts, helping get all parts and magnet perfectly centered. Make sure it is fully seated as this will define the magnet to encoder distance. Tighten the screws fully, but carefully. This is plastic.

![picture 3](images/Pitch/14T_pulley_idler.jpg)  

3) Insert the magnet from the AS5600 module package. There should be a diametrically magnetized magnet in the package 4 mm in diameter.

4) Insert the bearings into their seating without too much force. If they are forced they may bind.

5) Now assemble the sides with the pulley, magnet facing inside, and do NOT forget to also insert the 800 mm belt! 

![Pitch pulley outer](images/Pitch/pitch%20pulley%20outer.jpg)

![Pitch pulley inner](images/Pitch/pitch%20axis%20magnet.jpg)<br>
*Note, these images show the older 30T pulley with three M3 screws.*

6) Mount the encoder bracket and encoder with the IC facing inwards. Make sure the distance inside for the magnet and IC is about 1.6 mm. The recommended distance is between 0.5 to 3 mm so we aim somewhere between. The magnet face should line up pretty much with the face of the bracket when looking inside, that is one way to ensure the gap. The design when properly assembled should put the magnet correct by itself. If the magnet holder is loose you might have to apply some CA glue to it.  
> [!Note] 
> The green wire seen is *not* needed as the sense direction is controlled by software.

![Pitch pulley inner](images/Pitch/pitch%20pulley%20encoder.jpg)

7) Mount the IR sensor with m3 screws. 

The pitch motor mount, and pitch pulley holder can be mounted according to the drawing, or they can be positioned easily like this. Place the pitch pulley holder (not the motor mount) about 0.5 mm from the right edge (important otherwise the belt will not line up) and 0.5-2 mm from the front edge. This means practically flush to the board edges, just a little bit inside.

The motor mount should be the same distance from the right edge (0.5 mm), but wait with marking the holes until all is mounted including the belt. If the actual belt length differs a little from spec the mount position may need to be altered a little. So with belt in place and slightly tensioned, now mark the middle of the slotted holes and mount with screws.

## Pitch motor mount assembly
1) Melt in the M4 threads for the motor bracket as seen in the image above. 
2) Mount the planetary gear motor bracket with M4 screws.
3) Mount the IR sensor with m3 screws
4) Make sure the 775 motor axle is the right length. The listed motor in the parts list has an axle 5 mm too long. If this is the case for you, I suggest cutting it with a saw or a dremel. Wrap some tape around the motor first to not get metal shavings inside. Press the motor gear (pinion) onto the motor axle. 
5) Assemble the motor with the planetary gear by unscrewing the planetary gear screws. Pay attention to not lose the internal gears. Remove the top lid and screw that to the motor.
6) Reinsert the planetary gear screws and tighten.
7) Put the heat sink on the motor. Be careful to not move the outer thin metal casing of the motor (it is the motor magnet!). 
8) Put the motor mount to its position, but do not mount screws yet.
9) Mount the motor on the motor mount.
10) Put the 14T metal pulley in the belt and then onto the motor axle.
11) Tighten the belt to take out the slack, but not too tight. Too much just adds friction and bearing wear! 
12) Tighten the screws.
13) Clamp down the belt *gently* with the belt clamp and M4 screws, careful to not damage the belt. Push the clamp down with a finger to make it flat before tightening the screws. 

![picture 11](images/586192bde3df57644a383aedc942f37b159b3eecdab6fc77582b5a8502e853c4.jpg)  

# The Yoke controller
The yoke handle is printed according to instructions in 3D print. It is assembled using M3 x 6-8 mm socketed screws except for the back plate that is M4 + nuts. The handle uses M3 brass thread inserts of 6 mm (normal length), except for the two inserts under the hat plate, those are 4 mm long.

Cut the tube length so that it sits close to the casing front panel when fully pushed in, but don't go too close as a bit of free hand space is needed. You can always cut a little more later, but you cannot restore the tube if cut too short... **I have my tube length at 370 mm.**

The handle is attached to the tube with either a hose clamp of same type as that to the 56T roll pulley, or with a 31.8 mm bicycle saddle clamp. I used one with a lever so I can quickly adjust or remove the handle, but if you choose a sturdy one rated for 6 nm preferably you can use one without a lever for a nicer look. Note that there is an inner ridge that should go to the *outside* of the handle clamping endpiece. ![saddle-clamp-lever | width=200p](images/saddle-clamp-lever.jpg) 

Gently rub the end of the tube with a 120 sandpaper where the clamp piece will go and also the inside of the clamp piece. Insert the **Yoke Tube Insert** for strength, and slide on the yoke handle. Align the yoke with the pulley center mark and tighten the hose clamp.  

# Cable chain
The cable chain consists of two anchor points, one on the frame and one on a post at the end of the left rail and rotated 45 degrees. See pictures, or the drill template (drawing) for a guide to where to position the post. From one end of the anchor point we have 12-13 normal chain links, and **one** "endLink" that is simply a double male so it can attach to both female points at the end of the chain and the anchor points. See the [3D print guide](3D-Print#chain-link) for details.

The links are placed with the solid end pointing outwards, and the link covers on the inside. At the frame we guide the wiring from the patch panel and the yoke cable through the chain link. I found that the best solution was to let the frame wires go through all links, while the yoke cable enters the chain on the third link, where the cover is left out and we have a hole.

The cable chain may catch at the heatsink fan screws, but if you rotate the heatsink just a little bit inwards the cable chain runs free. Two fan mount screws diagonally attached is sufficient.

![cable chain](images/cable-chain.jpg)

# Casing
The casing is 3D printed as [described here](3D-Print#casing). 

Assembly steps:
1) First attach the front and back panels to the board with (wood) screws. Pre-drill the holes to avoid splintering.
2) Push in the 24V switch and power on LED at the front with wiring as [described here](Wiring#on-off-switch).
3) Mount the rear calibration button (and optional Reset button). 
4) Mount the USB connector
5) Pull the 24V cable though the rear panel hole and secure it on the inside. The simplest solution is a zip tie next to the hole which will stop any yanking on the cable.
6) Mount the desk clamps if wanted, described [below](#desk-clamps).
7) Pull the casing over and **first mount the front and rear panel with countershrunk m3 screws**.
8) Make sure the casing sits centered front-back and mark out the side holes. Pre-drill and screw in (wood) screws.

## Desk clamps
There are a pair of clamps designed to hold the yoke to the desk if you are not mounting more permanently. These clamps are to be printed in PETG with strong settings, maybe a bit over the general settings. There is a 69 mm long hole from top to bottom that is meant for a long 4 mm wood or construction type screw to be screwed in fully. This will strengthen the design considerably and make it almost unbreakable! I have had the clamps tensioned pretty strongly and it has never broken, keeping the yoke securely in place even through the toughest FFB tests. Secure the clamps in the cutouts of the front panel with a screw in its upper "lip".

![picture 10](images/e414f7e3e95e428956a39614b012468f01188c8eaa5a3cbeef937696cf4d5a10.jpg)  

> [!Important]
> Pre-drill the board holes with a smaller diameter drill to avoid the wood splintering. 

# Rubber feet
Some rubber feet if you are desk mounting are necessary. I recommend using some stickier type of feet. There are round black "rubber" feet I tried that was too hard and not working well at all. Sticky feet makes the yoke sit still. I would recommend putting feet in each corner and probably around the middle as well. If you move the yoke and the feet fall off the edge of the desk the nuts below may scratch your desk. There are some feet in the Parts List that worked fine, although there are many other options.

![Rubber feet](images/rubber-feet.jpg)

# The end result

Mine looks like this. I would be glad if you could post *your* pictures in the Thingiverse Makes section, or in the Discord server.

![My make](images/top%20view.jpg)

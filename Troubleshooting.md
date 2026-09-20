## First run verification
Make sure you have followed the guidelines of the [First Run](First-Run) section. 


 # Tools and diagnostics

 ## FFBTestTool
 This tool will test each and every FFB effect with exactly the parameters the Microsoft PID Specification documents. This tests the exact same protocol that a game uses. The tool will also graphically show the Joystick position that has been sent by the device.
 It will show the Joystick position reported to Windows.  

 > [!Caution]
 > With this tool you can specify the maximum amount of force that can be produced (Magnitude=10000). If doing so more than 3-4 seconds the motors may overheat! Never try it without motor heatsinks and fans. Running lower magnitudes and in short bursts is fine.
 
 ## Verify Joystick and in Windows Joystick control panel
 > hSows the Joystick position, same as FFBTestTool, plus buttons. 

The control panel settings is located under **Control panel->Hardware and sound->Devices and printers**
Under this overview you should be able to locate "Arduino Micro", "SparkFun Pro Micro" (depending on which "board" was selected during compilation) or the name you set yourself via the instructions in the [Firmware section](Firmware). Right click and select **Game device settings**. Another simpler way is to click on the Windows icon on the left hand side in the taskbar and type **joy.cpl** + Enter. This dialog should appear:

![picture 1](images/InitialStart/joy-cpl.jpg)  

Select your game device and click on **Properties**. Verify that the joystick follows the yoke movements perfectly in the Test tab. Click on the buttons and verify that they light up accordingly. The hat should follow the exact movements of the physical one.

![picture 2](images/InitialStart/joy-cpl-properties.jpg)  

> [!NOTE] 
> Never use the Windows settings to calibrate the joystick axis! No calibration should be done there! The full range of the axis is covered perfectly by the built-in calibration process.




## Glitch alert!
> [!IMPORTANT]
>If the yoke has been set up and working and it then suddenly is making weird things like slamming full force into a physical endstop, becoming unresponsive or behaving with jerky motion when turning the wheel back and forth - then it is very likely you have a glitch in the wiring. Please solder all wire connections near moving parts. This includes
>
> * The left and right IR sensors on the bottom of the frame. 
> * All connections to **both** of the AS5600 encoders. **This is especially important!** If encoder position is lost or misread then all forces will push in the wrong direction, usually into an endstop with great force. Even if the motor power is disengaged at the endstop sensor, the inertia will remain.   
>
> You can get away with not soldering these initially during testing, but please do not leave them as such. They will become loose over time. Hot glue to fix pin header connectors can also be used, but bear in mind that since the pin headers for these components need to be bent a bit extra to not run into moving parts, they lose a bit of "length" and the connector needs to be pushed in fully, but may lose contact later. Soldering solves all this. Sorry for the blurry image.

![soldering wires](images/Frame/IR%20sensors%20soldering.jpg)

## Beep codes
Look at the [Beep Codes](Beep-Codes) section for beep code explanations.

## Serial debugging of calibration
If malfunction is detected, i.e we get a sad beep but cannot understand its cause, then activate the Serial Monitor in the IDE and run a manual calibration by pushing the calibration button. There will be a message displayed with further information, e.g "Motor inverted!" indicating a wiring error (switched cables), or "Timeout!" which indicates that calibration waited for the endpoint to be found but it never did. This can be caused by no motor power (24 V not connected), miswiring at the motor driver or that the IR sensor at that end is not working. 

> [!Note] The serial debug log from the full calibration run is different from SERIAL_DEBUG setting in define.h which disables motors and only output logging of encoder positions, IR sensors and yoke buttons. Check out the [First Run](First-Run) section for more information on debugging.
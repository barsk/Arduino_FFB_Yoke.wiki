## First run verification
Make sure you have followed the guidelines of the [First run section](First-Run.md). 

## Glitch alert!
> [!IMPORTANT]
>If the yoke has been set up and working and it then suddenly is making weird things like slamming full force into a physical endstop, becoming unresponsive or behaving with jerky motion when turning the wheel back and fort - then it is very likely you have a glitch in the wiring. Please solder all wire connections near moving parts. This includes
>
> * The left and right IR sensors on the bottom of the frame. 
> * All connections to **both** of the AS5600 encoders. **This is especially important!** If encoder position is lost or misread then all forces will push in the wrong direction, usually into an endstop with great force. Even if the motor power is disengaged at the endstop sensor, the inertia will remain.   
>
> You can get away with not soldering these initially during testing, but please do not leave them. They will become loose over time. Hot glue to fix pin header conectors can also be used, but bear in mind that since the pin headers for these components needs to be bent a bit extra to not run into moving parts, they loose a bit of "length" and the connector need to be pushed in fully, but may loose contact later. Soldering solves all this.

## Beep codes
Look at the [Beep codes](Beep-Codes) section for beep code explanations.

## Serial debugging of calibration
If malfunction is detected, i.e we get a bad beep but cannot understand it's cause, then activate the Serial Monitor in the IDE and run a manual calibration by pushing the calibration button. There will be a message displayed with further information, e.g "Motor inverted!" indicating a wiring error (switched cables), or "Timeout!" which indicates that calibration waited for the endpoint to be found but in never did. This can be caused by no motor power (24 V not connected), miswiring at the motor driver or that the IR sensor at that end is not working. 
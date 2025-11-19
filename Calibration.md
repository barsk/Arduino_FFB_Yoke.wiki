> [!Important] Make sure you have run through [First Run](First-Run) first.

## Manual calibration

A full factory reset of the calibration parameters can be achieved by pushing the calibration button. The following steps are then performed:
    
1) Motor pulls yoke slowly and fully to **LEFT** roll position. When IR endstop is found it gives a short high pitch beep.
2) Motor pulls yoke slowly and fully to the **RIGHT** roll position. When IR endstop is found it gives a short high pitch beep.
3) Roll axis centers.
3) Motor pulls yoke slowly and fully to the **DOWN** pitch position (fully in). When IR endstop is found it gives a short high pitch beep.
4) Motor pulls yoke slowly and fully to the **UP** pitch position (fully out, towards you ). When IR endstop is found it gives a short high pitch beep.
5) Pitch axis centers.
6) Calibration datat is stored in EEPROM.
7) The default Spring Effect is enabled and the yoke centers with a bit of force. 
8) Calibration parameters are saved in EEPROM.

> [!Note] 
> if something went wrong above this may cause the yoke to center to the wrong position, usually slamming into an endstop and hang there. You have probably something wrong with the encoder readings. Glitch or wrong wiring? Glitch errors are hard to catch because they occur randomly and is caused by yoke movements. Soldering the connections solves this. Check the [Wiring section](Wiring) for more information.

If a low pitch (sad) beep is heard and calibration stops, enable Serial Monitor, restart the calibration process with the button and observe the logging, there should be some info on what failed hopefully. Maybe the motors ran in the wrong direction, or power was not on? Carefully investigate each step in the sequence above and see if a specific step failed.

# Subsequent startup calibration
Every time the yoke gets connected to USB and there is a valid set of calibration parameters in EEPROM, another quicker calibration is run. As the **roll axis** encoder can read *absolute* angle positions and the roll movement is within one revolution the roll axis simply reads out its parameters from EEPROM and is done. The **pitch axis** needs to find a reference point (endstop) since its movement is more than one revolution and we don't know where we are at start. So when plugging in the yoke it will move to the pitch-down endstop (fully in), and when found return to center. All done!

## Calibration misalignment
> [!Important]
> If the yoke axis has been moved, for instance by it being worked on and reassembled, or the pulley was a bit loose and the roll axis is a bit rotated - then a full calibration **must** be run again. Just push the calibration button! This can even be done when inside a game session if something came loose.


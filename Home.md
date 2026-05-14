
# SimInvent FFB Yoke
> [!Important]
> A bug has been fixed in the firmware for the initial run when EEPROM values has not yet been set. This caused some violent trembling on the pitch axis. This is now resolved in the new firmware!
> 
> ***Make sure you get the latest version of the source code, check FIRMWARE_VERSION 3 in defines.h!***
> 
> The speed limiter functionality is also initially disabled as it can cause interference problems and a processor crash, which can cause the motors to run with full power! It can be re-enabled in define.h line 142 when the yoke is confirmed to run without problems. Take care if you enable this! The settings tool will still show a slider for the speed limiter, but it is non-functional if it is disabled in the firmware. This will be resolved in a future update.

This is a fork of the [Gagagu Arduino FFB Yoke 2.0 project](https://github.com/gagagu/Arduino_FFB_Yoke). The goals of this fork was to add new features, achieve a smaller footprint, use cheaper and more accurate AS5600 magnetic encoders and maximize pitch travel distance. As a result, this project now features a total redesign of both hardware and software.

![picture 1](images/21169ba33b6bae37ba7570adfea2a07dccb77aa5b262574a68d43f0db6b112ef.jpg)  

![Settings tool](images/YokeTool-pitch.jpg)

## Table of contents

* 3D printed parts:
    * In the [CAD folder](https://github.com/barsk/Arduino_FFB_Yoke/tree/main/CAD)
    * thingiverse.com (todo)
    * printables.com (todo)
+ [Parts-List](Parts-List)
+ [Electronics (New)](Electronics)
+ [Electronics (Old Gagau v2.0 PCB)](Electronics_old)
+ [3D Print](3D-Print)
+ [Build-Guide](Build-Guide)
+ [Wiring](Wiring)
+ [Yoke handle](Yoke-Handle)
+ [Firmware](Firmware) 
+ [First run](First-Run)
+ [Calibration](Calibration)
+ [Beep-Codes](Beep-Codes)
+ [Settings tool](YokeTool)
+ [Troubleshooting](Troubleshooting)

## Use at your own risk
> [!Caution]
> DISCLAIMER! I am not responsible for any damage or injury to man or machine. Be careful when handling electric installations, electronics and mechanics. If handling electrical installations (230V) by yourself is not legal in your country or you feel unsure of your competence, take proffessional help! <br>
The motors are quite strong and can cause serious injuries if not handled with great caution. The yoke handle can move very quickly when power is applied. Be aware of moving parts, belts and pulleys.
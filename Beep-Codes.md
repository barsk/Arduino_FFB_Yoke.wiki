# Beep codes

The buzzer is used to communicate feedback of the yoke status

* A short high pitch beep - Happy sound. **All is well!**
    - Used to indicate endswitch found during calibratiuon process
    - When a serial command has been received successfully

* A low pitch, longer beep - Unhappy sound. **Error!**
    - Used in calibration if an expected endpoint is not found. This can be caused of:

        * Motor power (24V) is off
        * Endpoint IR sensors not functioning, or wrong wiring
        * Motors are reversed 
        * Encoders not working
    - Used to indicate serial communication error.

See [troubleshooting section](Troubleshooting.md) if error beeps are heard!



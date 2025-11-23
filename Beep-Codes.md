# Beep codes

The buzzer is used to communicate feedback of the yoke status

* A short high pitch beep - Happy sound. **All is well!**
    - Used to indicate end stop found during calibratiuon process
    - When a serial command has been received successfully

* A low pitch, longer beep - Sad sound. **Error!**
    - Used in calibration if an expected endpoint is not found. This can be caused by:
        * Motor power (24V) is off (travel timeout)
        * Endpoint IR sensors not functioning, or wrong wiring
        * Motors are reversed 
        * Encoders not working
    - Used to indicate serial communication error.

See the [troubleshooting section](Troubleshooting) if error beeps are heard.



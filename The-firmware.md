The firmware is available as an Arduino sketch in the repository.

The main tasks of the software is to:
* Measure the PWM signal from the EVSE
* Generate a PWM signal to the LIM, changing the duty cycle to indicate 32A whenever the EVSE indicates 16A or more
* Measure voltage levels of the PWM signal sent to the LIM to determine if the car needs the AC turned on
* Change the voltage of the CP signal to the EVSE accordingly

## EVSE PWM signal

## LIM PWM signal

[[Next: Cable assembly (AC wiring)|Cable assembly (AC wiring)]]
We now needed to design the electronics. This was a lengthy process, going through several prototypes.

Especially the compatibility with DC charging (powerline communication) proved to be difficult. In the final version, a small relay connects the charge port and LIM directly when connected to a DC charger. Only when connected to a charge cable with a PP resistor indicating that the cable is capable of at least 16A (ie. resistor 680Ω or smaller), the relay splits the connection and allows the electronics to communicate with both the LIM and the EVSE. Luckily, the standard for CCS DC charging states that the PP resistor must be 1500Ω. This corresponds to a 13A-charge cable, which won't allow us to charge on two phases anyway.

I won't go through all the prototype iterations, but instead describe the final design.

The schematics can be found in the repository; there's a PDF version available here: [[BMW i3 two-phase charging|https://github.com/HuntieDK/BMW-i3-two-phase-charging/raw/master/Circuit/BMW%20i3%20two-phase%20charging.pdf]]

The design was based around an ATtiny84 processor which has sufficient numbers of ports and timers for the job. The software was written in the Arduino framework using the ATtinyCore repository available here on github.

## Power supply
The top left corner of the schematics contains the power supply for the design. The positive side of J1 is connected to the fuse box in the car, feeding 12V permanently to the design. The CP signal (PWM) from the EVSE (J2 pin 3) is fed through L1/D4 and smoothed by C1. When a PWM signal is applied to the charging socket, T3 and T2 conducts, and the whole circuit springs to life. When no charger/EVSE is connected, there's no positive voltage on the CP pin, and the electronics shuts off. L1 works as a low-pass filter, so the high-frequency PLC signal isn't shorted by C1.

When powered on, the 12V from the car battery feeds through to IC2, which is a switch-mode 5V regulator. The 5V bus powers most of the electronics.

IC4 is a boost converter that generates a stabilized +/-12V from 5V. This is needed for generating a PWM CP signal for the car when not DC charging.

## PP signal handling
The bottom left corner of the schematics contains some FETs and some OPamps to interface with the PP line from the charge plug and the PP line going to the LIM.

When a charge cable is present in the charge socket, the plug presents a resistor between the PP line and ground. The resistor is measured by forming a voltage divider between it and R2. Assume for now that T1 is conducting. We can then measure the resulting voltage on the EVSE/charger side PP pin (J2 pin 6). The voltage is fed through to the dual comparator IC5 and compared to a voltage ladder (R13,14,15). As a result, T6 conducts if a resistor of 1500Ω or less is detected in the charging cable. Furthermore, if the resistor is 680Ω or less, T5 conducts as well.

The resistors R9 and R11 are used to present a PP resistor to the car's LIM. When the charging cable's PP resistor is 1500Ω, T6 conducts alone, thus connecting R11 to ground. The car's LIM sees this PP resistance through J2 pin 4 and knows that it must limit the charge current to 13A at most (as a 1500Ω resistor indicates a 1.5mm² cable).

When the charging cable's PP resistor is 680Ω or below, T5+T6 conducts together, thus putting R9 and R11 in parallel, equaling 220Ω. This indicates to the car that the cable is 6mm² and able to support 32A (even if the cable itself has a 680Ω resistor for a 2.5mm² cable). But that's OK, as we know the current of each phase won't be larger than 16A. Remember that the whole point of the electronics is to tell the car to pull 32A = 2x16A whenever at least 16A is available.

In this way, we present a 220Ω resistor to the car when the charging cable has a 220Ω or 680Ω resistor, and 1500Ω when the cable has a 1500Ω resistor.

Let's just get back to IC1 and T1. They measure the voltage that the car's LIM uses to measure R9/R11. When active, the car uses the same way of detecting the PP resistor: A voltage divider with a 300Ω resistor connected to 5V. We measured that at a very early stage of testing. We only supply 5V to the charge cable's PP resistor when the car itself is probing our internal PP resistors by applying voltage.

The reason for this has to do with DC charging. Unlike a normal EVSE, a CCS DC charger monitors the voltage on the PP pin. It is an error indication if the car drops the voltage on the PP pin, and the charger must shut down the DC current immediately. Without T1, the PP signal would be held against 5V even if the car pulled the PP pin low on the LIM. So it is a safety precaution that lets the CCS communication follow the standard.

## CP signal handling

As described earlier, the CP signal handles two things; the EVSE signals maximum current to be drawn by the car (by altering duty-cycle of PWM signal), and the car indicates to the EVSE to turn on the AC by pulling down the high part of the signal to specific voltages.

The CP signal is routed through relay RE1. When not engaged, the CP signal is routed directly from charge socket to LIM. As mentioned earlier, this has to do with letting the high-frequency PLC signal through when DC charging.

The relay engages whenever the PP resistor in the connected cable is measured to be less than 1500Ω. The FET T9 which controls the relay, gets its gate signal from the IC5B comparator (described above).

### EVSE CP signal

When the relay engages, the EVSE CP signal is sent to two circuits. The small circuit consisting of R21, R23, R24 and C10 is an adaption circuit that changes the +/-12V PWM signal to the 0-5V range acceptable by IC6. The values are selected so that the CP_IN signal crosses the internal 1.1V bandgap reference in IC6 when the PWM signal changes polarity. Thus we can get an interrupt whenever the CP signal from the EVSE changes.

The other circuit is T8 and D6 + resistors. This circuit is used to signal to the EVSE to turn on the AC when needed. This is according to the standard for AC charging. The top end of the signal must be pulled down to 9V when a car is present, and down to 6V when charging must start. The two resistors corresponds to these voltages, given that the EVSE has an output impedance of 1kΩ. Thus, IC6 can decide when to turn on the AC from the EVSE.

### LIM CP signal

With the relay engaged, we also need to produce a CP signal for the LIM. The PWM signal is generated by IC6 (CP_OUT signal), and changed to +/-12V by IC3. The latter is actually a FET gate driver, but its good rail-to-rail pulling capabilities is also perfect for this use. The signal is presented to the LIM through R17 according to the standard.

We also need to be able to detect whether the LIM asks for the AC to be turned on (so we in hand can pass on the information to the EVSE). The +/-12V signal is shaped to 0-5V by R27,28,29 and sent to IC4 for measurement on an analog port.

## The rest
In the top/right corner we find J7 and J8. J7 is an in-system-programmable (ISP) port used to program IC4. J8 is connected to the MISO pin which is used for debug RS232 output.

In the circuit we also find the JFETs T4 and T7. They short out some of the input signals so +5V from the LIMs CP connection won't flow into unpowered ICs (thus flowing through clamping diodes into the supply, partially powering the circuit). When the circuit is turned on by a CP signal, the gates on the JFETs are pulled down to -12V, so they stop conducting.

Finally we find some overvoltage protection to handle static electricity when connecting/disconnecting plugs. It is handled by D1 and D3. D3 needs to be a low-capacity diode, as it is placed where the PLC signal flows. These are the only SMD components in the build as is.

D2 in the supply current shorts spikes in the 12V supply, and F1 will blow if the supply is above 18V for too long.

# Summary
The circuit transforms the PP signal so that a 16A cable will seem to the LIM as a 32A cable. Also the CP signal is intercepted in that case, and the IC4 will do the modification of the CP signal from software.

# PCB design
The circuit and PCB designs are both created in KiCad and available in the repository. Some custom component layouts have been added and is taken from the KiCad library also provided.

[[Next: The firmware|The firmware]]
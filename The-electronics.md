We now needed to design the electronics. This was a lengthy process, going through several prototypes.

Especially the compatibility with DC charging (powerline communication) proved to be difficult. In the final version, a small relay connects the charge port and LIM directly when connected to a DC charger. Only when connected to a charge cable with a PP resistor indicating that the cable is capable of at least 16A (ie. resistor 680Ω or smaller), the relay splits the connection and allows the electronics to communicate with both the LIM and the EVSE. Luckily, the standard for CCS DC charging states that the PP resistor must be 1500Ω. This corresponds to a 13A-charge cable, which won't allow us to charge on two phases anyway.

I won't go through all the prototype iterations, but instead describe the final design.

The schematics can be found in the repository; there's a PDF version available here: [[BMW i3 two-phase charging|https://github.com/HuntieDK/BMW-i3-two-phase-charging/raw/master/Circuit/BMW%20i3%20two-phase%20charging.pdf]]

The design was based around an ATtiny84 processor which has sufficient numbers of ports and timers for the job. The software was written in the Arduino framework using the ATtinyCore repository available here on github.


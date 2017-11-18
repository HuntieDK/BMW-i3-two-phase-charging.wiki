As found during the initial tests, we needed to intercept the CP (control pilot) and PP (proximity pilot) signals to make the car charge at a higher rate than the EVSE indicates. These signals are described in the ISO 61851 standard. The short story:

The CP signal is used by the EVSE to indicate how much current, the EV is allowed to draw. It is indicated using a PWM signal (increasing duty cycle indicates larger current). The signal is also used by the car to ask the EVSE to turn on charging (this is done by changing the voltages of the PWM signals).

The PP signal is used by the car to determine that a charge plug is inserted, and by measuring the resistance between PP and ground, the car can determine the cable thickness and draw current accordingly.

One more thing had be taken into account when designing the wiring: The CCS DC charging system uses power line communications to create an IP based network between car and charger, allowing for more advanced communication. The signal is interposed on the CP and ground lines. We can't interfere with this signal, as we then wouldn't be able to DC charge the car any more.

As standard, the CP and PP signals are routed from the charge port to the unit called "LIM" (charge interface). The LIM does all the communication with the connected EVSE/charger. The LIM is located under the rear right panel to the left of the charge port:
[[/images/LIM.jpg|LIM placement and wiring]]

The thin, black LIM connection cable contains a ground wire (unisolated/brown), CP signal (white) and PP signal (white/brown).

We needed to cut the signal cable between the LIM plug and charge port, extend the ends and connect them to the needed electronics. The standard wiring schematics looks like this:
[[/images/Control signal schematics standard.png|Control signal schematics standard]]

We needed to change it tho look like this:
[[/images/Control signal schematics modified.png|Control signal schematics modified]]

Preferably we wanted the electronics to be placed inside the passenger cabin for easy access. We found out that there's a lot of free space under the rear seat, so we decided to place the electronics there.

As the CP/ground wires carry the powerline communication signal (up to 30MHz), we're best off using shielded cable. We decided to use a length of shielded CAT6 ethernet patch cable (about 2m), using two shielded pairs for the LIM and charge socket connections (one pair for each connection, running the CP and PP signals through the two wires in the pair). The rest of the wires would be grounded. The RJ45 connector would be kept in one end of the cable for easy connection to the electronics. The other end would be connected to the split LIM connection cable with a waterproof connector.

The cable could be routed from underneath the seat behind the trims inside the right side of the car. Under the right side trim, there's an air vent where the cable could be fed out to the LIM (see picture above). The vent turned out to contain a simple one-way valve (a rubber flap), so later on we decided to drill a hole in the body instead, allowing the cable to be fed out through a fitting (thus not obstructing the vent). More about this later.

[[Next: The electronics|The electronics]]
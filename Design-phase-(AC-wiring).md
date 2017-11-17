Having performed the initial tests, the design phase could begin. We needed to figure out how to modify the cabling, and the electronics had to be designed.

The first problem was the type-2 charging socket in the car: It is only equipped with pins for one phase. We needed at least one more pin for the second AC phase.

[[/images/Missing pins.jpg|Missing pins]]

We decided to dismantle the charge port to determine if adding a pin in the existing socket was possible. The rear right side panel (surrounding the charge socket) was removed (we'll get back to how later) and the socket disassembled. The pins in the AC and DC ports turned out to be anchored in one cover for AC and one for DC. Sadly the AC cover wasn't prepared for adding extra pins; it would be quite impossible due to the molding of the cover. Note here how we removed the DC pins from the assembly:

[[/images/Standard charge port.jpg|Standard charge port]]

We even acquired the cheapest charge port cable kit (single-phase type 2, no DC, BMW part #61126828063) to see if a pin could be moved; sadly it couldn't.

As it was deemed almost impossible to add the missing pin in a mechanically stable way, we looked for other options. Luckily, the newer i3 models can be delivered with 3-phase type-2 charging, and thus have a socket equipped with all pins. We ended up bying the charging cable set for this i3 version, BMW part # 61129396545. Luckily the housing was compatible with the old socket, allowing us to connect the DC pins from the old socket in the new, retaining the AC part from the new socket. The cable set looks like this (we actually don't need the DC wires):

[[/images/Three phase cable set.jpg|Three phase cable set]]

So the job was laid out. From parts, splice a cable that sends phase 1 from the charge socket to the EME, phase 2 to the KLE, and leave phase 3 unused.

We decided to be able to restore the car to the original configuration, ie. we would like to retain the original cabling. The existing test cable could be spliced to the 3-phase cable assembly for the EME connection. The plug from the other end of the test cable would be needed as a blind plug for the KLE output socket (to keep KLE happy to have both plugs installed). The connection to the KLE input could be made from the cable assembly we unsuccessfully bought for "pin transfusion" (as mentioned above) - the other end spliced to the three-phase cable.

The standard setup in the car on the AC side looked like this:

[[/images/AC schematics standard.png|AC schematics standard]]

And we wanted to change it to this (the black dots being splices):

[[/images/AC schematics modified.png|AC schematics modified]]

Note that the one-phase cabling uses these colors:
* Brown = Neutral
* Red = Live

While the three-phase cabling uses these colors (which are European standard):
* Blue = Neutral
* Brown = Live phase 1
* Black = Live phase 2
* Gray = Live phase 3

As can be seen, the EME and KLE share the neutral connection. The EME gets live from phase 1, while KLE gets live from phase 2. As phase 1 is always present on chargers, the EME will always have AC. The KLE won't have AC on single-phase chargers.

[[Next: Design phase (signal wiring)|Design phase (signal wiring)]]
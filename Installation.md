# Installation

All preparation was now done. Next step was therefore to start the modification of the car. First task was to remove the rear right side panel:

## Removing right rear side panel

To be able to install the new cabling, the right rear side panel had to be removed. It is held by four bolts in the rear right passenger door opening, three in the trunk opening, and it is connected to the inner wheel arch trim with four bolts. All bolts are removed with an 8mm wrench. Finally there's a bolt behind the rear bumper.

newTIS.info has a description for removing the panel (see link below). In this description, removing the rear bumper is a prerequisite. However, after removing the four bolts in the wheel arch, it is possible to remove that bolt with a little bit of finesse: Reach in under the inner wheel arch trim with an 8mm ratchet wrench to remove it. Also note that the rear bumper and right rear panel is connected by four plastic clips. Take care not to pull them apart forcefully; instead, reach in under the inner arch trim and try releasing them one by one by hand.

[[newTIS.info: Removing and installing rear side panel|https://www.newtis.info/tisv2/a/en/i01-i3-rex-hat/1VnXc0vah6]]

Also, the plate covering the motor in the trunk should be removed (unscrew the eight allen screws). Take care when handling the screws holding the motor cover page; they are mounted in neoprene nuts that can be damaged.

The charge port was unscrewed from the base, allowing us to remove the DC connector. Note that the brown ground wire has been cut (end hovers over the orange AC cable in the picture below); this is necessary to be able to remove the old single-phase assembly:
[[/images/Standard charge port.jpg|Standard charge port]]

In the motor area, unplug the AC cable from the KLE. Also unplug the orange KLE/EME interconnection cable. This cable can be challenging to disconnect from the KLE without removing rear bumper as the space is narrow, so it is difficult to depress the connector flaps and pull the connector out at the same time. We ended up using a wire strip to hold the connector flaps in.
[[/images/Disconnect old AC charging cable.jpg|Disconnect old AC charging cable]]

Also, the thick yellow/green ground wire from the charge port must be disconnected from the chassis. It is bolted to the chassis in the void to the right of the REX engine. Hard to reach with a wrench but possible. Note that there's one more gounding wire connected to the the chassis here; it will have to be reconnected later as well.
[[/images/Ground connection.jpg|Ground connection]]

The AC cable is now free in both ends; only held by cable strips in the orange cable guide and the guide in the engine compartment. Cut the strips and remove the AC cable part with care, leaving the DC cable in place.

The new 2-phase AC cable can now be fed back in the same way. It can be a bit difficult to feed the two new connectors back through the opening between engine bay and right panel void - it is best to have a helper during this task.

Connect the two connectors to EME and KLE respectively (make sure to connect them correctly corresponding to phase 1 and 2 connection). Connect the green/yellow ground cable from the new assembly to the bolt where the old ground connection was unbolted. Remember to reconnect the smaller wire as well.

Back at the power inlet, he ground connection for the new assembly must now be joined with the ground wire that was cut earlier. Solder and crimp the connection.

The DC pins of the old cabling can now be mounted in the new connector socket.

All the cabling can now be re-stripped to the orange cable guide and secured in the engine bay.

Even if the electronics haven't been connected yet, you can test that charging works with the new cable. However you will need a 32A three-phase charger to verify that 15-16A is drawn at the two first phases, as the signal-modifying electronics is missing.

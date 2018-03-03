## Cable assembly (AC part)

We started out creating the new spliced cable assembly. We wanted it to work like this:
[[/images/AC schematics modified.png|AC schematics modified]]

First step was cutting the purchased parts to length. The box-shaped three-phase plug of the new cable assembly was cut off close to the plug. We laid up the cables in parallel to determine where to cut them. A decision was made to make the splice as far away from the KLE and EME connectors as possible, as the EME sits on the moving motor assembly. Having the splice in the right side of the engine bay also keeps it in good distance from the hot REX exhaust system (which sits inside the left side of the bumper).

We decided to make the splice approximately here:
[[/images/Cable lineup.jpg|Cable lineup]]

As can be seen, we lined up the KLE/EME connector cables next to the AC part of the new 3-phase assembly. The spliced cable + connectors should end up being as close to the same length as the three-phase AC cable was with connector. It must be at least that length to reach from charge port to KLE/EME, but preferably not much longer, as extra cable will be difficult to find room for.

With the length of the test cable given, we cut the EME cable to the same length, and cut the three-phase cable to be 85cm measured from the black block in the charge socket end. We didn't measure the old test cable but it was cut appx. 8cm from one of the end plugs.

The three-phase assembly had the DC cabling removed. The ground wire from the DC cabling had to be cut to separate them:
[[/images/Dismantle 3-phase assembly.jpg|Dismantle 3-phase assembly]]

The DC pins and cable can then be removed - note that a five-point "tamper proof" torx bit is needed for this:
[[/images/Remove DC part.jpg|Remove DC part]]


### Splicing

We took great care to ensure good splicing quality and keeping the splicing water-proof. For splicing, we used 6mm2 glue-sealed butt splice connectors from TE (TE part # DS-10-12-RS / RS part # 533-651). These are spliced first, then shrinked with a hot air gun to create a waterproof glued seal. A large set of crimp pliers is necessary. Also we used a double layer of of 16mm ø glue-wall crimp 

The KLE- and EME connector cables had the outer insulation removed, and they were held together by a strip:
[[/images/EME KLE connectors.jpg|EME- and KLE connectors]]

The shields were twisted together:
[[/images/Splicing AC 1.jpg|Splicing AC 1]]

As we wanted the splicing as waterproof as possible, the KLE and EME cables were glued together with hot-melt glue, filling the spaces between the cables:
[[/images/Splicing AC 2.jpg|Splicing AC 2]]
 
After that, a length of heat shrink tubing was added over the hot melt glue and skrinked. The applied glue should melt again in the process to make a good seal:
[[/images/Splicing AC 3.jpg|Splicing AC 3]]

First of all, the neutral wires to the EME and KLE were joined. As the conductors are 6 mm² each, but the butt splices can only hold 6mm², the conductors are halved to appx 3mm² each (this is not a problem, as the reduced cores will only carry 16A):
[[/images/Splicing AC 4.jpg|Splicing AC 4]]

The outer halves of the conductors were removed. The insulation ends were joined with hot-melt glue much like the outer insulation, and the two other halves of the neutral wires were twisted:
[[/images/Splicing AC 5.jpg|Splicing AC 5]]

The splice was carefully placed on the joined cable end, ensuring that all cores went into the splice position, and the isolation was well within the butt splice sleeve:
[[/images/Splicing AC 6.jpg|Splicing AC 6]]

The splice was crimped:
[[/images/Splicing AC 7.jpg|Splicing AC 7]]

Another splice was added and crimped to the live wire going to the EME, and the shield was reduced and shortened so it would fit in a butt splice as well. The other red live wire (going to the KLE) is kept a bit longer to avoid having all of the splices the same place.
[[/images/Splicing AC 8.jpg|Splicing AC 8]]

The three-phase cable had about 7cm of the outer insulation removed. The shield was twisted up, and some heat-shrink tubing applied (we even had yellow/green heat-shrink tubing available):
[[/images/Splicing AC 9.jpg|Splicing AC 9]]

We were now ready to join the cable ends. But before doing that, REMEMBER to add one or two longer pieces of glue-walled heat-shrink tubing to the 3-phase cable end (to seal up the whole splice area afterwards)!

The rest of the wires could then be spliced. After the physical crimping, the butt splices were heated with a hot air gun, shrinking and sealing them to the individual wires. Note how the combined brown wires from the KLE/EME cables were connected to the blue wire (neutral) in the 3-phase assembly. The EME live was connected to phase 1 (brown wire) and KLE live was connected to phase 2 (black wire). Don't get confused by the different color codes used in the various cable sets. [[/images/Splicing AC 10.jpg|Splicing AC 10]]

The grey stub had some hot melt glue applied to seal the copper end and some heat-shrink tubing added. The end was heated well through, melting the glue and shrinking the tubing. A better way would be to use a shrinkable end plug instead of this DIY-version.
[[/images/Splicing AC 11.jpg|Splicing AC 11]]

The outer layers of tubing could now be applied, securing and sealing the whole area. Actually we decided to wait until the assembly had been tested in the car. In this way, we could perform a burn-in test, checking for hot-spots under full load. However the end result looked like this:
[[/images/Finished 2-phase cable.jpg|Finished 2-phase cable]]


### KLE output stub plug
The newly created cable assembly would be connected to the EME and KLE inputs, but the KLE also has an output socket. This would need to have a blind plug mounted to keep the KLE sealed and happy. We used the other (short) end of the test cable for this. Outer insulation was removed, and the wire ends were sealed the same way as the grey wire before:
[[/images/Splicing AC 12.jpg|Splicing AC 12]]

An outer layer of heat-shrink tubing was added, and the stub end plugged with a bit more hot glue. The finished stub plug ended up looking like this (again, more elegant end sealing could've been applied):
[[/images/KLE stub plug.jpg|KLE stub plug]]

[[Next: Installation|Installation]]
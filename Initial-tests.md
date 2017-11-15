Initially, we needed to establish how the two charging units (KLE/EME) worked together when charging the battery. We removed the engine apartment cover in the trunk, exposing motor and electronics.

Here's how the standard AC charging connections are wired:

[[/images/Standard wiring.jpg|Standard wiring]]

Note how the AC line from the charge port enters the KLE. On the left of the KLE, another AC line connects the KLE to the EME. The immediate assumption was that the two connectors on the KLE were coupled in parallel. We tested that by removing the two AC connectors from the KLE and measured the resistance between them. True enough: The input and output sockets were connected directly.

This setup is actually quite clever: If the car does not have a KLE, the AC line from the charging inlet can be connected directly to the EME instead. For cars with KLE, the AC line is looped through the KLE first. (Actually this is not completely true; later we discovered that the two sockets are a bit different, so it is not possible to connect the plugs the wrong way).

# Splitting KLE and EME
Next step in the test was to remove the connection between the KLE and EME units to feed them from separate power phases. To perform this test, we acquired an extra KLE/EME interconnection cable (BMW part # 12437647012). We cut the cable 5-10cm from one end. The cable turned out to be a shielded 2x6mm² which as expected is good for carring 32A. The shield carries ground connection; the red wire is phase and brown wire is null. The white strings are just for mechanical stability.

Note that the connectors have two control wire connections in addition to the AC connections. These are not fed through the cable, but are interconnected in each end. This makes it possible for the car to verify correctly connected plug.

[[/images/Test cable.jpg|Test cable]]

The long half of the test cable was connected to a blue 16A CCE plug to allow a separate power feed. We removed the interconnector wire from the EME end and connected our test cable instead, thus allowing us to feed an alternate power phase to the EME. For the test, we used a three-phase EVSE and made a separate connection from one of the unused phases to a 16A CEE socket connected to the test cable. The EVSE was based on a Viridian/Mainpine controller and set up so the charge current could be changed in 1A steps from 6A to 32A.

[[/images/EVSE test connection.jpg|EVSE test connection]]

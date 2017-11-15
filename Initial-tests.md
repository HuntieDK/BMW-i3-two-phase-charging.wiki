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

The EVSE was connected to a power meter so we could measure the current drawn on each phase (EME/KLE) for each setting on the EVSE. We started out at 6A, increased to 32A, then decreased to 6A again. The drawn currents can be seen in this table:

| EVSE current indication (A) | EME current (A) | KLE current (A) |
| ---: | ---: | ---: |
| 6 | 5.7 |  |
| 7 | 6.7 |  |
| 8 | 7.6 |  |
| 9 | 8.5 |  |
| 10 | 9.5 |  |
| 11 | 10.4 |  |
| 12 | 11.4 |  |
| 13 | 12.4 |  |
| 14 | 13.4 |  |
| 15 | 14.4 |  |
| 16 | 7.7 | 7.8 |
| 17 | 8.2 | 8.3 |
| 18 | 8.7 | 8.8 |
| 19 | 9.2 | 9.3 |
| 20 | 9.6 | 9.7 |
| 21 | 10.1 | 10.2 |
| 22 | 10.6 | 10.7 |
| 23 | 11.0 | 11.2 |
| 24 | 11.6 | 11.7 |
| 25 | 12.0 | 12.2 |
| 26 | 12.5 | 12.7 |
| 27 | 13.0 | 13.1 |
| 28 | 13.4 | 13.6 |
| 29 | 14.0 | 14.1 |
| 30 | 14.4 | 14.6 |
| 31 | 14.8 | 15.2 |
| 32 | 14.8 | 16.1 |
| 31 | 14.8 | 15.3 |
| 30 | 14.4 | 14.6 |
| 29 | 13.9 | 14.1 |
| 28 | 13.4 | 13.6 |
| 27 | 12.9 | 13.2 |
| 26 | 12.4 | 12.7 |
| 25 | 11.9 | 12.1 |
| 24 | 11.4 | 11.7 |
| 23 | 11.0 | 11.2 |
| 22 | 10.4 | 10.7 |
| 21 | 10.0 | 10.2 |
| 20 | 9.5 | 9.7 |
| 19 | 9.0 | 9.2 |
| 18 | 8.7 | 8.8 |
| 17 | 8.2 | 8.3 |
| 16 | 7.8 | 7.8 |
| 15 | 7.3 | 7.3 |
| 14 | 6.8 | 6.8 |
| 13 | 6.3 | 6.4 |
| 12 | 5.9 | 5.9 |
| 11 | 10.5 |  |
| 10 | 9.5 |  |
| 9 | 8.6 |  |
| 8 | 7.6 |  |
| 7 | 6.7 |  |
| 6 | 5.7 |  |

Note how the EME handles the charging alone until 16A is indicated by the EVSE. For larger currents, the EME and KLE pulls about the same current each (although the EME never goes above 15A, so the maximal charge current is actually 31A, not 32A). When the current decreases again, the EME takes over the whole job when the EVSE indicates less than 12A, so there's a hysteresis when the indicated power goes up and down. Looking at this table, it becomes clear that the KLE doesn't kick in before the car wants to pull more than 15A from the charger.

# First test conclusion

The goal of the project is to be able to connect the car to a common 3-phase 16A charger and then charge with 2x16A (well, according to the table above, 15A+16A). However to convince the car to do that, we have to send a higher current indication to the car than presented from the charger. When the charger indicates 16A, we should indicate 32A to the car. So we need to intercept the CP and PP control signals in the charging socket to "fix" the signals.

The first conclusion from the table above is that we need to double the current indication from 16A to 32A to get the car to pull current from both chargers. However, we can't simply double the current indicated by the EVSE, as the current isn't split between the units before the car wants to pull more than 16A. So if we have a three-phase, 12A EVSE and double the current indication to 24A, we might risk that the car pulls 1x15A (if the battery SOC is sufficiently high).

So the end result is that we need to pass all currents <16A to the car as-is, but when the EVSE current indication reaches 16A, we can safely double it to 32A.

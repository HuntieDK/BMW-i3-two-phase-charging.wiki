Initially, we needed to establish how the two charging units (KLE/EME) worked together when charging the battery. We removed the engine apartment cover in the trunk, exposing motor and electronics.

Here's how the standard AC charging connections are wired:

[[/images/Standard wiring.jpg|Standard wiring]]

Note how the AC line from the charge port enters the KLE. On the left of the KLE, another AC line connects the KLE to the EME. The immediate assumption was that the two connectors on the KLE were connected in parallel. We tested that by removing the two AC connectors from the KLE and measured the resistance between them. True enough: The input and output sockets were connected directly.

This setup is actually quite clever: If the car does not have a KLE, the AC line from the charging inlet can be connected directly to the EME instead. For cars with KLE, the AC line is looped through the KLE first. (Actually this is not completely true; later we discovered that the two sockets are a bit different, so it is not possible to connect the plugs the wrong way).

# Splitting KLE and EME
Next step in the test was to remove the connection between the KLE and EME units to feed them from separate AC phases. To perform this test, we acquired an extra KLE/EME interconnection cable (BMW part # 12437647012). We cut the cable 5-10cm from one end. The cable turned out to be a shielded 2x6mm² copper cable which as expected is good for carrying 32A. The shield carries ground connection; the red wire is live and brown wire is neutral. The white strings are just for mechanical stability.

Note that the connectors have two control wire connections in addition to the AC connections. These are not fed through the cable, but are interconnected in each end. This makes it possible for the car to verify correctly connected plugs.

[[/images/Test cable.jpg|Test cable]]

The long half of the test cable was connected to a blue 16A CCE plug to allow a separate power feed. We removed the interconnector cable from the EME end and connected our test cable instead, thus allowing us to feed an alternate power phase to the EME. For the test, we used a three-phase EVSE and made a separate connection from one of the unused phases to a 16A CEE socket connected to the test cable. The EVSE was based on a Viridian/Mainpine controller and set up so the charge current could be changed in 1A steps from 6A to 32A.

[[/images/EVSE test connection.jpg|EVSE test connection]]

The EVSE was connected to a power meter so we could measure the current drawn on each phase (EME/KLE) for each setting on the EVSE. We started out at 6A, increased to 32A, then decreased to 6A again. The currents drawn can be seen in this table:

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

The first conclusion from the table above is that we need to double the current indication from 16A to 32A to get the car to pull current from both chargers. However, we can't simply double the current indicated by the EVSE, as the current isn't split between the units before the car wants to pull more than 15A. So if we have a three-phase, 12A EVSE and double the current indication to 24A, we might risk that the car pulls 1x15A given charge current reduction due to a high battery SOC. That would blow a fuse.

The end result is that we need to pass all currents <16A to the car as-is, but when the EVSE current indication reaches 16A, we can safely double it to 32A. So we can only charge on two phases on 16A EVSEs, but it's still an improvement.

# Second test
Another thing we needed to test was caused by the fact that we still wanted the car to be able to charge from a single phase EVSE. If the KLE is connected to live phase #2 in the type 2 connector on a single-phase EVSE, there will be no AC supply to the KLE; only the EME would have AC supply. We needed to ensure that this wouldn't cause a charging error.

So we set out to try this: We connected power to the EME (but not to the KLE) to see the car's reaction to this situation. Luckily no charging error was presented in the dashboard. The car pulled as much power as allowed by the EVSE and possible by the EME. EVSE current indications above 15A just resulted in the EME pulling 15A. When the KLE was connected to power (even in the same charging session), the power draw reverted to the table above.

# Second test conclusion
Luckily, the car presented no error in the dashboard when the KLE was disconnected. So we didn't need to add a contactor to switch the KLE between the first and the second phase lives depending on whether we had access to one or three phases. However we discovered one small pitfall: When the KLE has no power during charging, it internally logs an error condition called "implausible voltage". It doesn't prevent charging, but a BMW dealer might wrongly conclude that there's a KLE error to fix. It should be possible to clear the error with a ODB error code reader; it is certainly possible with the BMW ISTA+ diagnostics software. Probably best to inform the dealership when the car is in for service.

As suggested, an alternative solution would be to install a contactor that can switch the KLE power between phase 1 (same as EME) and phase 2. Then it would be needed to sense the phase 2 voltage and pull the contactor accordingly. I decided to live with the logged errors, as I almost always charge on a three-phase EVSE.

# Overall test conclusion
All in all, the tests indicated a "go" for the project. The requirements for the electronics were given (indicate 32A charging to the car whenever the EVSE indicates 16A or more), and luckily we avoided having to add a contactor as charging continues to work even if the KLE has no power connection.

[[Next: Design phase (AC wiring)|Design phase (AC wiring)]]
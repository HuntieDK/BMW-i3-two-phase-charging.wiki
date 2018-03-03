Welcome to the BMW-i3-two-phase-charging wiki!

These pages describe how upgrading the original 60Ah BMW i3 to accept charging from two power phases can be accomplished.

Please note that the author takes no responsibility for the information herein and work done based on the description. You need to have electrical, mechanical and electronic skills to perform the physical modification in a safe manner.

## Background

I purchased my first electrical vehicle (EV) in late 2015, a BMW i3 Rex. I enjoy all aspects of driving an EV, however one design element of the i3 posed a problem in my home country, Denmark. The electricity companies have a common set of rules regarding how power-consuming units can be connected to the power grid.

We generally use a 3-phase Y system (230/400V) in Denmark as in most of Europe. However in many countries, households only have access to a single phase, and individual households are then distributed between the phases. Not in Denmark: Most households (all modern ones) have all three power phases accessible.

The rules state that when drawing larger currents than 16A, the load must be distributed between two or more power phases. Thus, we seldom see 32A single-phase outlets, whereas three-phase 16A outlets are common for power-hungry household equipment such as stoves.

## The problem

So here's the problem: The first-generation i3 can only charge from one power phase. When equipped with "AC fast charging" option, it can draw up to 32A from that single phase. But this current is not legally available on a single phase in this country.

Internally, the charge current in the first-generation i3 is split between two units, the EME (motor electronics) and the KLE (extra charging unit for fast AC charging). When charging at full power, each unit draws 15-16A, but as they're connected in parallel, the total draw is up to 32A.

The newer i3 versions (that are available with 94Ah battery) can be equipped with three-phase charging in the European Type 2 version, so the problem has been fixed by BMW for newer cars. But I was stuck with 16A charging (taking up to 7 hours for a full charge) in my late '15 Rex.

## The solution

After a lot of initial tests, I decided to develop a modification for my '15 i3 Rex so it could charge from two 16A phases. It is accomplished by splitting the supply for the two charger units (KLE/EME), feeding them from two separate phases. The modification details will be described in this WIKI.

[[Next: Initial tests|Initial tests]]
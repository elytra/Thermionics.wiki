# Torque and RPM

## Powertrain Networks

Motive power in this mod is always about rotating some kind of axle and gear system. Axles can be placed in straight lines, and wherever they make corners or cross, the axle gets "promoted" into a gearbox. In this way, powertrains can be split or combined, and either two engines can share a load, or an engine can drive two loads. Or more!

Powertrains drive the majority of machines in this mod, due to the simple expediency that most devices require rotation. Some tasks, like pulverizing plant material into dyes, are so "easy" a human can do them, and other tasks, like pulverizing diamonds, most engines can't handle. So let's look at the systems reason for why:

Whenever you have a machine connected to a powertrain network, it places a "load" on the network: You need a certain amount of Torque to drive that action. Machines won't always need the same Torque, and if the requirement suddenly jumps up, and you don't have enough Torque capability in your network to drive the sum of all the loads, you'll find that the entire network locks up, as gears always will when they can't overcome the work. That's key: The sum of all the loads. So in some cases it's actually better to split your machines up into manageable work groups.

Once the torque requirement has been met, the system will start to spin up to the highest RPM it can maintain at that load. Higher RPMs usually get work done faster... to a point. It is unknown at this point whether grinding flint too fast starts fires.

## Getting Motive Power

The most basic motive power is the hand crank. However, it's insufficient torque to even turn a long axle; you need to plug it directly into a load object, and even then, it can barely handle the load for many tasks. As mentioned, it can grind up flowers, it can churn butter, it can wash clothes. It can't smash rocks.

Mysterious visitors from the far lands speak of even further lands where they make water or wind turn wheels. We've never seen technology like that, but if it did, we're sure it would be inferior to the hand crank in some way. After all, energy doesn't just happen for free over time.

In large industrial systems, typically you get motive power out of a conversion: Either you use heat energy to drive a turbine (through either air or water convection), or you spin up an electric motor (from forge energy).

The final method, which we hope to have the technology for some day, is the horse mill. However, we imagine we'd have to feed those horses quite a bit more in order to work them that hard.
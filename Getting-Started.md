## Getting Started / Ore Processing / Your First Thermionics Base

# Build a Hammer

Two sticks and a block of iron, gold, lead, invar, or diamond gets you a big, heavy earth-wrecking tool. Make a big hole in the ground. You'll need some materials for what comes next.

# Build a Firebox

![Firebox Recipe: Iron ingots in a box shape](https://github.com/elytra/Thermionics/blob/master/doc/recipe/firebox.png)

The firebox is a dead-simple metal box where, if you throw stuff inside to burn, it gets hot. You can then use the heat to do work.

# Build an Oven

![Oven Recipe: Iron ingots in a box shape, but with one copper ingot at the bottom](https://github.com/elytra/Thermionics/blob/master/doc/recipe/oven.png)

The Oven performs all the same tasks as a Furnace (cooking, smelting), but much faster, and with less wasted heat. It also has a comparator override, hopper support, and all the other niceties you'd expect to let you set up redstone controlled minecart networks. Or, you know, you could just pipe stuff in and out.

# Connect More Machines

![Copper Heat Pipe Recipe: Copper ingots in a vertical line](https://github.com/elytra/Thermionics/blob/master/doc/recipe/heatpipe.png)

Heat diffuses through anything that's heat-conductive. Copper happens to be a fantastic heat conductor, and travels efficiently along hollow tubes. This way we can make cheap heat pipes and move heat to all our machines. Or, in some cases, concentrate the heat of many fireboxes on one machine

# Make a Convection Motor

![Convection Motor Recipe: Iron blocks, copper ingots, a silver ingot, and a redstone torch in a complex, seemingly-arbitrary shape](https://github.com/elytra/Thermionics/blob/master/doc/recipe/convectionmotor.png)

Convection motors provide the second kind of power in Thermionics: rotary power. While heat is almost hesitant in its diffusion, rotary power is extremely proactive, moving very quickly and efficiently across longer distances. However, motors cause a large, constant power drain unless specifically shut off with redstone. Motors also react in very expected, realistic ways to changes in workloads: Heavier work slows the motor down for everything connected, and too much work locks the motor up completely!

**So as you're getting started, slap a lever on that motor so you can shut it off.**

# Make a Hammer Mill

![Hammer Mill Recipe: Iron blocks, iron ingots, a silver ingot, and a flint in a complex, seemingly-arbitrary shape](https://github.com/elytra/Thermionics/blob/master/doc/recipe/hammermill.png)

Hammer mills are your ore doubler. They grind one ore into two dusts, much like other grinding machines in other mods. This machine requires rotary power, which for early-game means hooking it up to a Convection Motor. Just remember to shut off the motor when not in use! Or better yet, run a comparator out of the Hammer Mill, into a block, put a redstone torch on the block, and feed that signal to the motor. If there's nothing in the mill, the motor gets shut off.

# Connect Even More Machines

![Wood Axle Recipe: A vertical line of wooden planks](https://github.com/elytra/Thermionics/blob/master/doc/recipe/axle.wood.png) ![Iron Axle Recipe: A vertical line of iron ingots](https://github.com/elytra/Thermionics/blob/master/doc/recipe/axle.iron.png)

Axles move rotary power along a straight line, up to 16 blocks. If you orient them vertically, they can also be used as firepoles for rapid, safe descents! (and you can sneak to grab tightly onto the axle and stop yourself)

![Gearbox Recipe: Iron blocks, iron ingots, and a silver ingot in a complex, seemingly-arbitrary shape](https://github.com/elytra/Thermionics/blob/master/doc/recipe/gearbox.png)

Gearboxes can turn and split rotary power in any direction. They can also be used as range-extenders, supplying another line of up to 16 blocks (15 axles and another machine or gearbox). Gearboxes and axles can be pushed/pulled by pistons, slime blocks, and frames. Imagine the ways you could automate such a system!

# Stockpile Tons of Stuff

More content is coming, so keep your machines busy. I'll try to make some Dr. Purpur (the beverage of choice for intellectuals) available soon so you can stay refreshed and focused on **science**!
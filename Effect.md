# Effects
In ccFireworks an effect is a collection of [Shots](https://github.com/TheClowner/ccFireworks-support/wiki/Shot) which are all fired from the same location. Each shot has it's own delay (in game ticks) and angle control. 

![Effect Examples]()

## Effect Commands

`/frw effect create <name>` - Create a new effect.   
`/frw effect clone <name> <newName>` - Make a copy of an existing effect.    
`/frw effect delete <name>` - Delete an Effect.   
`/frw effect edit <name>` - Open the Effect Editor GUI.   

`/frw effect fire <name> atMe [Direction] [AngleOffset]` - Fire the effect at your location.   
`/frw effect fire <name> atLocation [world] <x> <y> <z> <Direction> <AngleOffset>` - Fire the effect at specified location.   
`/frw effect fire <name> atMortar <MortarName> [AngleOffset]` - Fire the effect at specified mortar.  
> Direction is the direction the angle should be viewed from, and is a cardinal direction - i.e. `N` for North or `E` for East.  
> AngleOffset is the angle the effect is fired at, 0 is vertical -ve is to the left, +ve to the right.    

> All `<name>` parameters support folders - eg. `showName/effectName` will store the effect in a folder called showName
> These folders are displayed within the selector GUI when creating effects/sequences, and can be useful to organise your shots.
> When tab-completing the commands, press the right arrow key after typing/selecting a folder to see the children.

## Built-in Effects
ccFireworks ships with over 2500 built in effects, which make use of the [built-in shot](https://github.com/TheClowner/ccFireworks-support/wiki/Shot#built-in-shots) types to create a range of Barrages, Fan Slices, Zippers for each shot category.
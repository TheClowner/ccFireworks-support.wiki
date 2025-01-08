# Mortars
A mortar, in ccFireworks, is a location in the world where you will launch fireworks from.

Each mortar has a given location in the world, as well as a direction and angle offset.

The direction dictates which way 'angle' is applied to shots it fires - i.e. if the direction is north, the angle will be in the East/West plane so that it looks good for people watching the display facing North. 

The angle offset sets a base angle for the mortar, all shots and effects will be fired relative to this angle. 
Angles set in Effects and Sequences are then added to this angle. 

## Mortar Commands
`/frw mortar create <MortarPath>`
> Create a new mortar, at your current location.    Direction will be based on where you are facing

`/frw mortar delete <MortarPath>`
> Delete an existing mortar

Mortar Settings:
`/frw mortar setLoc <MortarPath> [World] [X] [Y] [Z] [Direction] [Angle]`
> Set in-game location, either uses your location or the given co-ords.

`/frw mortar setDirection <MortarPath> <N|S|E|W>`
> Set the Mortar's cardinal direction

`/frw mortar setAngle <MortarPath> <Angle>`
> Set the Mortar's firing angle offset

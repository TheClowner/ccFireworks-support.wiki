# Shots
In ccFireworks, a shot represents a single firework effect. E.g. a single comet, mine, rocket or shell.    
Shots can be used to create [Effects](https://github.com/TheClowner/ccFireworks-support/wiki/effect), or directly fired in [Sequences](https://github.com/TheClowner/ccFireworks-support/wiki/sequence).   

ccFireworks comes with over 900 built in shots, but you can create your own.    
Built in shots, as much as possible, follow real-world naming of firework effects.   

### Shot Types

There are four Shot Types, each of which has unique options:
- `ROCKET` - Aerial firework explosion (i.e. vanilla rocket). i.e. Shells
- `PROJECTILE` - Launch any minecraft entity into the air. i.e. Comets
- `PARTICLE` - Spawns particle-based fireworks. i.e. Fountains, Strobe
- **New in 1.2.0** `HYBRID` - Uses other shots as an explosion [Read More](https://github.com/TheClowner/ccFireworks-support/wiki/Hybrid-Shots)

### Shot Commands
`/frw shot create <name> <type>`    
Create a new shot, of the given type

`/frw shot clone <name> <newName>`    
Create a copy of an existing shot

`/frw shot edit <name>`    
Open the Shot Edit GUI

`/frw shot delete <name>`    
Delete a shot

`/frw shot fire <name> atMe [direction] [angle]`    
Fire the given shot at your location, with the specified direction/angle (optional)

`/frw shot fire <name> atLocation [world] <x> <y> <z> [direction] [angle]`    
Fire the given shot at specified location, with the specified direction/angle (optional)

`/frw shot fire <name> atMortar <mortarName> [angle]`    
Fire the given shot at given mortar, with specified angle (optional)

> All `<name>` parameters support folders - eg. `showName/shotName` will store the shot in a folder called `showName`   
> These folders are displayed within the selector GUI when creating effects/sequences, and can be useful to organise your shots.   
> When tab-completing the commands, press the right arrow key after typing/selecting a folder to see the children. 

### Shot Editor
ccFireworks has a GUI based shot editor - which allows you to change the following options:   
*Depending on shot type/settings, not all options have an effect*

![Shot Editor GUI](https://clownercraft.net/static/images/ccFireworks/GUI/Shot-AngleRandom.png)

* **Flight Time**: How long the shot flies through the air before exploding.
* **Flight Time Random**: A random factor applied to the shot's flight time.
* **Launch Power**: The speed at which the shot is launched. 
* **Launch Power Random**: A random factor applied to the shot's launch power. 
* **Angle Random**: A random factor applied to the shot's launch angle.
* **Particle Trail**: For `ROCKET` or `PROJECTILE` shots, this adds a trail of particles that follows the shot. For `PARTICLE` shots this sets which particle / particle Data to use.
* **Glow**: Whether the launched firework/entity should Glow and in what colour. 

# Built In Shots
You can find images below showing what each type of built in shot looks like:
Many of these have multiple variations for colour or flight time. 

## Comets 
A single firework star fired into the air from the ground, often with a trail of sparks/particles following it.   
Available in a range of colours with various trail particle types.   

### Coloured Comets
![Colour Comet Demo Gif]()
Available with or without particle trail.
> *Use invisible light blocks in the air to illuminate the particles for best effect

### Other Comet Trails
![Comet Trail Demo Gif]()
Each trail type has versions with different coloured stars.

## Fountains
Showers of sparks launched from the ground.   

### Particle Fountains
![Fountain Demo Gif]()

### Jets
![Jet Demo Gif]()
A single burst of particles, creating a mine like effect

### Waterfalls
![Waterfall Demo Gif]()
Falling particles

# Mines
A single burst of sparks launched from the ground.   

### Single Colour Mines
![Mine Demo Single Colour]()
Each colour is available as 'Mini' 'Plain' or 'Trail' types.

### Multi Colour Mines
![Mine Demo Multi Colour]()
Each colour is available as 'Mini' 'Plain' or 'Trail' types.

## Shells
Firework explosion, detonating in the air after being launched from the ground. 

### Single Colour

### Multi Colour

## Special
A range of other shots, including TNT explosions and Strobe effects. 

### TNT
![TNT]()

### Strobes and Salutes
![Strobes & Salutes]()

### Particle Shells
![Particle Shells]()
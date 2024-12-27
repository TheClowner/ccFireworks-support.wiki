# Shots
In ccFireworks, a shot represents a single firework effect. E.g. a single comet, mine, rocket or shell.    
Shots can be used to create [Effects](https://github.com/TheClowner/ccFireworks-support/wiki/effect), or directly fired in [Sequences](https://github.com/TheClowner/ccFireworks-support/wiki/sequence).   

ccFireworks comes with over 300 built in shots, but you can create your own.    
Built in shots, as much as possible, follow real-world naming of firework effects.   

### Shot Types

There are three Shot Types, each of which has unique options:
- `ROCKET` - Aerial firework explosion (i.e. vanilla rocket). i.e. Shells
- `PROJECTILE` - Launch any minecraft entity into the air. i.e. Comets
- `PARTICLE` - Spawns particle-based fireworks. i.e. Fountains, Strobe

// TODO - Examples

### Shot Commands
- `/frw shot create <name> <type>` Create a new shot, of the given type
- `/frw shot clone <name> <newName>` Create a copy of an existing shot
- `/frw shot edit <name>` Open the Shot Edit GUI
- `/frw shot delete <name>` Delete a shot

> All `<name>` parameters support folders - eg. `showName/shotName` will store the shot in a folder called `showName`   
> These folders are displayed within the selector GUI when creating effects/sequences, and can be useful to organise your shots.   
> When tab-completing the commands, press the right arrow key after typing/selecting a folder to see the children. 

### Shot Editor
ccFireworks has a GUI based shot editor - which allows you to change the following options:   
*Depending on shot type/settings, not all options have an effect*

* **Flight Time**: How long the shot flies through the air before exploding.
* **Flight Time Random**: A random factor applied to the shot's flight time.
* **Launch Power**: The speed at which the shot is launched. 
* **Launch Power Random**: A random factor applied to the shot's launch power. 
* **Angle Random**: A random factor applied to the shot's launch angle.
* **Particle Trail**: For `ROCKET` or `PROJECTILE` shots, this adds a trail of particles that follows the shot. For `PARTICLE` shots this sets which particle / particle Data to use.
* **Glow**: Whether the launched firework/entity should Glow and in what colour. 
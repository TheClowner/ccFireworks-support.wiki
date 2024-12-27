![ccFireworks - Minecraft fireworks sequencer plugin](https://clownercraft.net/static/images/ccFireworks/ccFireworks-mainBanner.png)   

[Support Discord Server](https://discord.gg/zr5jStNQAn)    
[Buy on Spigot]() ✪ [Buy on BuiltByBit]() ✪ [Buy on Polymart]()   


## About ccFireworks

ccFireworks expands on vanilla fireworks to open up finer control for creating displays.    
While this plugin aims to make fireworks *easier* some technical knowledge is still required.    

ccFireworks does not currently include an editor for vanilla rockets - you'll need to either craft fireworks manually or use another plugin to create vanilla effects. (eg. EssentialsX's `/firework` command or [FireWork Maker](https://www.spigotmc.org/resources/firework-maker.45768/))

**Support is only offered for Minecraft servers running 1.20 through 1.21.4, and only Spigot or Paper.**
**Other server forks are not officially supported.**

Originally built for the [Clownercraft Network](https://clownercraft.net/)

## Basic Concepts
ccFireworks uses a few key concepts to store and manage firework data: 

**[Shot](https://github.com/TheClowner/ccFireworks-support/wiki/Shots)** A single firework shot, ie. one rocket.    
**Effect** A chain of shots fired from the same location.    
**Mortar** An in-world location where fireworks can be shot from.    
**Sequencer** A group of effects or shots assigned to Mortars with timing. 

### Bundled Items
ccFireworks currently comes with a selection of pre-made shots to get you started. These cannot be edited directly, but can be cloned in order to modify. 

### Shots
Each shot is a single firework, typically being one rocket. There are a few sub-types: `VANILLA_ROCKET` `VANILLA_PROJECTILE` `VANILLA_PARTICLE` *Not yet implemented* and `CUSTOM_FIREWORK` *not yet implemented*.    

Each shot has options to control the speed and flight time, as well as customisable random factors.    
They can be fired from by command, or are used to build Effects.

### Effects
An Effect is a collection of shots, all launched from the same spot.    
Each shot can be independantly angled and delayed. 

They can be fired by command. 

### Mortars
A set location within the world to launch fireworks from.    
Mainly a shorthand to avoid repeatedly entering the same coordinates. 

Future versions may allow for in-world mortars that can be fired with redstone. 

### Sequences
A sequence is the main way of sequencing a fireworks display. 

Each sequence contains a series of 'cues' - each of which can trigger either:
- A Shot
- An Effect
- Another Sequence

Each cue has a set delay in ticks from the last, as well as a control for angles. 
Shots and Effects will also need allocating to mortars, multiple can be selected for each cue. 
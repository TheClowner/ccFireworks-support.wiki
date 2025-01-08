# Getting Started with ccFireworks
ccFireworks is a powerful sequencing tool for minecraft fireworks.   

This page serves as a guide to help you create your first display with the plugin - so will skip over some of the complexities. 

# Basic Concepts
ccFireworks uses a few key concepts to store and manage firework data: 

**[Shot](https://github.com/TheClowner/ccFireworks-support/wiki/Shot)**    
A single firework shot, ie. one rocket.    
There are three main types: `ROCKET`, `PROJECTILE` and `PARTICLE`, which relates to what is spawned in the game:
> * `ROCKET` types use the vanilla firework rocket explosions
> * `PROJECTILE` types will spawn a minecraft entity and fire it into the air
> * `PARTICLE` spawns minecraft particles

ccFireworks has a range of shots that come with the plugin, though you can make your own too!   
The built in shots roughly follow real-world names for firework effects.   

**[Effect](https://github.com/TheClowner/ccFireworks-support/wiki/Effect)**   
A chain of shots fired from the same location.    
Each shot has it's own delay and angle control - allowing creation of fans and zipper cakes. 

ccFireworks has a range of effects that come with the plugin, though you can also create your own!

**[Mortar](https://github.com/TheClowner/ccFireworks-support/wiki/Mortar)**   
An in-world location where fireworks can be shot from.    

**[Sequence](https://github.com/TheClowner/ccFireworks-support/wiki/Sequence)** 
A group of effects, shots or other sequences assigned to Mortars with timing.

# Setting up a display

To create a display, we'll setup where we want the fireworks to launch from, then create a sequence that will spawn the fireworks at those locations:

> **A note on naming**   
> All items within ccFireworks support using a folder structure in names. 
> Simply use a / in the name to create a folder - e.g. `myFireworkShow/redShot` would be an item called 'redShot' inside the 'myFireworkShow' folder. 
> This can be useful to group together your shots, effects, mortars and sequences for each show, or have similar types together. 

## Setup your firing positions
How you layout your firing positions is up to you, but for each single point a firework may launch from:

Stand in the location and use **`/frw mortar create <name>`**

The direction you are facing also matters here, as the angle options in effects and sequences will be relative to where you stand, you can directly set this direction using **`/frw mortar setDirection <name> <N|S|E|W>`** to select North, South, East or West. 

Each mortar can also have a default angle - which can be useful for example to place positions around a wheel (like London do for their new year fireworks) or force your fireworks to always fan out.   
Use the command `/frw mortar setAngle <name> <angle>` to do this. Angle should be a decimal number in degrees.  

You can also use `/frw mortar setLoc <x> <y> <z>` to update the location

## Create sequences
Now you've got somewhere to launch the fireworks, let's setup a sequence.

Create your sequence using: `/frw sequence create <name>`   
You can then open the sequence GUI with `/frw sequence edit <name>`   

![Sequence Editor GUI Example](https://clownercraft.net/static/images/ccFireworks/GUI/SequenceEditor-Overview.png)

Within this gui, you can add **cues** to your sequence, each of which can be a **Shot**, **Effect** or another **Sequence**. 
Each cue has it's own delay and angle controls, as well as selecting which mortar(s) it fires from.

Once you've added a few cues to your sequence, hit the test fire button in the top right to watch the display. 

You can then trigger your display with `/frw sequence fire <name>`

## Create your own Shots and Effects

If the built in shots and effects don't quite do what you want, you can create your own.
You can either build them from scratch, or clone the built in ones to modify:

Create a new shot: `/frw shot create <name> <type>` 
> Types are: `ROCKET`, `PROJECTILE`, or `PARTICLE`

Clone an existing shot: `/frw shot clone <name> <newName>`
> NB. the tab completion can be a bit funny with folders in the shot name; Press the right arrow key after the / to update the list of tab-completions. 

You can then edit the shot with `/frw shot edit <name>`
See the [Shot page](https://github.com/TheClowner/ccFireworks-support/wiki/Shot) of this wiki for more info.

`/frw effect create <name>`
`/frw effect clone <name> <newName>`
> NB. the tab completion can be a bit funny with folders in the effect name; Press the right arrow key after the / to update the list of tab-completions. 

You can then edit the effect with `/frw effect edit <name>`
See the [Effect page](https://github.com/TheClowner/ccFireworks-support/wiki/Effect) of this wiki for more info.

## Triggering Music
For the moment, the best way to trigger music in time with your display is to create a `command` cue in your sequence, which starts your music.   
Integration with OpenAudioMC and NoteBlockAPI is planned, but not yet implemented. 
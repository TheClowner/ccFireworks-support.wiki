Welcome to the ccFireworks-support wiki!

ccFireworks expands on vanilla fireworks to open up finer control for creating displays.    
While this plugin aims to make fireworks *easier* some technical knowledge is still required.    

ccFireworks does not currently include an editor for vanilla rockets - you'll need to either craft fireworks manually or use another plugin to create vanilla effects. (eg. essentials' `/firework` command or FireWorkMaker)

As the plugin is still in development, some elements are not yet implemented. The best way to build a fireworks display as it stands now is to build whatever shots and effects you need, and then trigger them through commands - likely with command blocks.    

## Basic Concepts
ccFireworks uses a few key concepts to store and manage firework data: 

**Shot** A single firework shot, ie. one rocket.    
**Effect** A chain of shots fired from the same location.    
**Mortar** An in-world location where fireworks can be shot from.    
**Sequencer** A group of effects or shots assigned to Mortars with timing. *Not yet implemented*.   

### Shots
Each shot is a single firework, typically being one rocket. There are a few sub-types: `VANILLA_ROCKET` `VANILLA_PROJECTILE` `VANILLA_PARTICLE` *Not yet implemented* and `CUSTOM_FIREWORK` *not yet implemented*.    

Each shot has options to control the speed and flight time, as well as custimisable random factors.    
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
A sequence allows you to time and trigger Shots, Effects and other sequences.

Once created, you add 'cues' to the sequence, each of which has a delay, angle override as well as options to select which mortars to fire from. 
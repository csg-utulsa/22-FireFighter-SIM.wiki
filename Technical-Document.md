# Overview

This document contains a brief overview of various classes and functions written for this project, as well as some setup and troubleshooting information where relevant.


# Classes
## Random Generation (RG)
> ### RG_Spawns
> _Manages the creation of new potential spawnpoints for player, hazard, and rescue target entities. Includes editor functions such as auto-sorting the spawns into their respective groups, creating empty spawnpoints, and support for prefab variants of each spawnable entity type._

> **Setup:** Add the script to an empty object titled "Spawns", then select the "Spawnpoint" resource from within the Assets/Prefab folder and place it in the "SpawnablePoint" field in the inspector. It is also suggested that you create child objects titled "PlayerSpawns", "FireSpawns", and "RescueSpawns" inside of the RG_Spawns object for these new RG_Spawnpoints to be attached under. Next, create an empty gameobject titled "Entities" and place inside it two empty child objects titled "RescueTargets" and "FireHazards" respectively.

> **To Use:** Scroll to the bottom of the Inspector, select your desired SpawnType, then click "Create New Spawnpoint" to create an RG_Spawnpoint object of the given type at the RG_Spawns object's current position. Feel free to move said RG_Spawnpoint wherever you feel like at this point. If you choose to copy-paste an existing RG_Spawnpoint, remember to hit the "Autosort Spawnpoints" button on RG_Spawns in order for the new point to be recognized! If the setup was successful, upon entering play mode, objects will spawn randomly at the designated points until reaching the requested allotment given to them in the properties of RG_Spawns.

> **Troubleshooting:** If you receive runtime errors following the deletion of existing RG_Spawnpoint objects, I advise hitting the "Autosort Spawnpoints" button in the RG_Spawns Inspector panel. As far as I am aware, there are no callbacks available for me to automate this following the deletion of an object within the editor, so unfortunately, if you delete a RG_Spawnpoint after it has been autosorted into its respective list in RG_Spawns, you must manually tell it to autosort again to remove the empty spawn list entry.


> ### RG_Spawnpoint
> _A storage class that contains data used to spawn one of the three SpawnTypes available to the RG functions. Does nothing unless a properly set-up RG_Spawns object also exists._


## Entities and Objects
> ### RescueEntity
> _The class used to designate a "Rescueable Entity", i.e. the objects required to be collected in order to successfully complete the game. Contains code to destroy itself and decrement the rescue-remaining counter upon player collision, but that's about it._


## Game State
> ### GameManager
> _An absolute leviathan of a class that controls the game and whatnot. It's probably best to mess with it as little as possible given how confusing a lot of the static vs public stuff inside it is. After all, seeing as how UIManager actually tackles the callbacks to change game state for win conditions (don't ask me why, because I honestly cannot recall), I suggest changing win conditions within that class instead and only venture into GameManager if you need to change loss conditions or alter the StartGame or GameOver functionality._

> **Setup:** Attach to an empty game object and alter the time property however you see fit.

> **Troubleshooting:** If you get a runtime error on start, nine times out of ten it's going to be this bucket of bolts. Make sure all the UI objects listed in its Start event exist in the scene (and are named properly), and you should be good to go.


> ### UIManager
> _Handles updating the UI counters whenever a call is made to its "UpdateUI()" function (recommend doing that whenever you change a tracked value within GameManager or the like)._

> **Setup:** Attach to an empty game object and select the relevant UI text objects for each field in its inspector.

> **Troubleshooting:** If you start getting runtime errors after setup, it's probably because you haven't plugged in the required UI text objects within its inspector window.


> ### CanvasController
> _Files my taxes. No, it actually just controls the canvas. How remarkable! Moves UI elements so that they are always drawn exclusively on the nearest canvas to the player. A very odd implementation, but the alternative was rewritting GameManager to allow for multiple canvases and take the performance hit, so magical teleporting UI won out._

> **Setup:** Place onto an empty gameobject and place all potential recipient canvases as children. It is recommended to have UI elements only present in one of these child canvases (ideally the first one in the hierarchy) and leave the rest empty.


## Helper Classes
> ### Mathext
> _Contains functions to extend existing math function capability. Currently includes "Wrap()", which acts like Mathf.Clamp but pushes a number back to the minimum if it goes over the maximum (think the screen borders on Mario Bros arcade or something), and "IsWholeNumber()", which should be self explanatory._


> ### Stringext
> _Contains functions to extend string function capability. Currently includes "NumberPad()", which alter a string representation of a number to contain the required number of significant digits (useful for timers or retro-styled score counters), and "StringIsSpecialCharacter()", which indicates whether a given letter string is an alphanumeric character._


## Unused
> ### LayoutRandomizer
> _Creates a maze with a random layout from a list of room variants and various arguments. For more information on how to set up, check out the scene titled "TestScene" within the Assets/Scenes folder, because I can't quite recall exactly how it worked at this point._


> ### RoomData
> _For use with LayoutRandomizer. Contains information about rooms created by the maze generation system._


> ### WalkTest
> _Allows for keyboard input in moving the player. Used to function properly, but does not any more for some indiscernible reason._


> ### UI_Pulse
> _Lerps between a set of colors over a given amount of time._


> ### UI_Typewritter
> _Procedurally types a given string using the provided inspector properties. Can be told to remain stationary upon finishing, or to autofade._
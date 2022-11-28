## Overview





## -=- Classes -=-
### - RG_Spawns -
_Manages the creation of new potential spawnpoints for player, hazard, and rescue target entities. Includes editor functions such as auto-sorting the spawns into their respective groups, creating empty spawnpoints, and support for prefab variants of each spawnable entity type._

**Setup:** Add the script to an empty object titled "Spawns", then select the "Spawnpoint" resource from within the Assets/Prefab folder and place it in the "SpawnablePoint" field in the inspector. It is also suggested that you create child objects titled "PlayerSpawns", "FireSpawns", and "RescueSpawns" inside of the RG_Spawns object for these new RG_Spawnpoints to be attached under. Next, create an empty gameobject titled "Entities" and place inside it two empty child objects titled "RescueTargets" and "FireHazards" respectively.

**To Use:** Scroll to the bottom of the Inspector, select your desired SpawnType, then click "Create New Spawnpoint" to create an RG_Spawnpoint object of the given type at the RG_Spawns object's current position. Feel free to move said RG_Spawnpoint wherever you feel like at this point. If you choose to copy-paste an existing RG_Spawnpoint, remember to hit the "Autosort Spawnpoints" button on RG_Spawns in order for the new point to be recognized! If the setup was successful, upon entering play mode, objects will spawn randomly at the designated points until reaching the requested allotment given to them in the properties of RG_Spawns.

**Troubleshooting:** If you receive runtime errors following the deletion of existing RG_Spawnpoint objects, I advise hitting the "Autosort Spawnpoints" button in the RG_Spawns Inspector panel. As far as I am aware, there are no callbacks available for me to automate this following the deletion of an object within the editor, so unfortunately, if you delete a RG_Spawnpoint after it has been autosorted into its respective list in RG_Spawns, you must manually tell it to autosort again to remove the empty spawn list entry.

### - RG_Spawnpoint -
_A storage class that contains data used to spawn one of the three SpawnTypes available to the RG functions. Does nothing unless a properly setup RG_Spawns object also exists._
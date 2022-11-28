## Overview





## -=- Classes -=-
### - RG_Spawns -
_Manages the creation of new potential spawnpoints for player, hazard, and rescue target entities. Includes editor functions such as auto-sorting the spawns into their respective groups, creating empty spawnpoints, and support for prefab variants of each spawnable entity type._

**Setup:** Add the script to an empty object, select the Spawnpoint resource from within the Assets/Prefab folder, then scroll to the bottom of the Inspector, select your desired SpawnType, then click "Create New Spawnpoint" to create an RG_Spawnpoint object of the given type at the RG_Spawns object's current position. Feel free to move said RG_Spawnpoint wherever you feel like at this point, though it is suggested that you create child objects titled "PlayerSpawns", "FireSpawns", and "RescueSpawns" inside of the RG_Spawns object for these new RG_Spawnpoints to be attached under. Finally, create an empty gameobject titled "Entities" and place inside it two empty child objects titled "RescueTargets" and "FireHazards" respectively. 

**To Use:** If the setup was successful, upon entering play mode, objects will spawn randomly at the designated points until reaching the requested allotment given to them in the properties of RG_Spawns.

### - RG_Spawnpoint -
_A storage class that contains data used to spawn one of the three SpawnTypes available to the RG functions. _
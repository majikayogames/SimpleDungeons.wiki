Welcome to the SimpleDungeons wiki!

This wiki will document the API and basic usage. There is also a tutorial video here: https://www.youtube.com/watch?v=v58l05FsdPs

# Basic usage

1. Clone this repo or download as a zip.
2. Copy the contents of the addons folder to your project's addons directory.
3. Enable the plugin in Project Settings > Plugins > SimpleDungeons.
4. Add a new DungeonGenerator3D to your scene.
5. Create the room scenes of your dungeon. All rooms must inherit DungeonRoom3D (you can create custom DungeonRoom3D classes as long as they inherit DungeonRoom3D).
- Upon creating a DungeonRoom3D, you will see a voxel grid appear, and you can change the dimensions of the room in voxels ![image](https://github.com/majikayogames/SimpleDungeons/assets/152851004/36413ad3-ae6d-45d6-aa2f-4a98d43fb777)
- To add doors to your dungeon room so it can be connected to the rest of the dungeon, add nodes with names prefixed by DOOR for required or DOOR? for optional ![image](https://github.com/majikayogames/SimpleDungeons/assets/152851004/758bc94d-0471-463a-bfa0-a0c969c48d6f)
6. Create the corridor room scene of your dungeon. The corridor room must be 1x1x1 in voxels and have 4 optional doors, one on each side. The corridor room will be used when pathfinding, to connect all rooms together.
7. Ensure the voxel scale of your DungeonGenerator3D matches the voxel scale on each of your DungeonRoom3Ds. If the voxel scale is not the same, the room Node3Ds will be scaled, perhaps even non-uniformly, so that the voxel scale matches. A warning will be printed in the console if your voxel scales do not match.

## DungeonGenerator3D API

### Signals

#### signal done_generating()

Emitted when the DungeonGenerator3D completes its generation.

#### signal generating_failed()

Emitted when the DungeonGenerato3D fails its generation, and no retries are left. If you properly construct your dungeon, this shouldn't happen. You can increase the max_retries or max_safe_iterations values if it is failing, but realistically it should never really need to retry more than once. If it is failing frequently, you may need to adjust your dungeon so rooms can separate and connect properly.

### Variables

### Functions

## DungeonRoom3D API

### Signals

#### signal dungeon_done_generating()

Emitted when the DungeonGenerator3D completes its generation. You can use this signal for example to hide unused door models and replace them with walls. See the script example in `addons/SimpleDungeons/sample_dungeons/with_dev_textures_rooms/corridor.tscn`. The RemoveUnusedDoors node contains a script which connects to the dungeon_done_generating signal to remove the door nodes. Another example is in `res://addons/SimpleDungeons/sample_dungeons/lowpoly_kit_1_rooms/corridor.gd`, where we have an inherited DungeonRoom3D class, which basically does the same thing just using an alternate method, you could do either one. But in the low poly kit corridor script, we also hook the dungeon_done_generating signal to remove unused collision pieces and hide unused door/wall models.

### Variables

### Functions

## Door class

The Door class is a helper class contained inside the DungeonRoom3D file.

### Variables

### Functions
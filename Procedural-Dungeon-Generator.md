## Video Demonstration of the Project
* [https://www.youtube.com/watch?v=6KuTQcIwJwY&t=37s](https://www.youtube.com/watch?v=6KuTQcIwJwY&t=37s)
* [https://www.youtube.com/watch?v=X9jiuh2B890](https://www.youtube.com/watch?v=X9jiuh2B890)

## Uses of this generator
* Developers that need a quick and easy Dungeon generator to test out game mechanics or need to generate a basic layout: walls, floor, ceiling, corners, as a starting point.
* The download does not contain any prefabs.  However, you can drag your own prefabs into the folder labeled "Resources" and then place them into the appropriate subfolders: "Walls", "Floors", "Ceilings", "Corners".

## How it works
* The generator is a tile-based system, using "room first" binary space partitioning to divide up the rooms.  A corridor is then calculated to each room's center from the nearest available room's center.  
* Every position that will be occupied by gameobject is stored in a series of hashsets which is optimal for avoiding duplicates, calculating overlaps and calculating exceptions.

## How to use
* navigate to the "Generators" folder from the "Assets" folder.  You will find a script called "BaseProfile".  Attach it to an empty gameobject in the scene.
* navigate to the "Resources" folder from the "Assets" folder.  You will see four empty folders: "Ceilings", "Corners", "Floors", "Walls".  Place the appropriate prefabs (at least one for each folder) into its corresponding folder.
* The Script called "BaseProfile" has a set of fields to help tweak the generator to suit common needs of a tile based system.

# Field Descriptions
### Position: 
* the starting position of the generator in world coordinates.

### Size: 
the size of the dungeon in world coordinates.

### Tile Length
the length of each tile.  This value dictates how far apart the floors, walls, ceilings, and corners will be from each other. 

### Minimum Room Size: 
the minimum size that all rooms are rooms are not allowed to be smaller than.

### Room Minimum Offset: 
the border shrinkage that occurs along the top left corner.

### Room Maximum Offset: 
the border shrinkage that occurs along the bottom right corner.

### Shortest Side Minimum: 
the minimum size of the shortest side of the room.

### Shortest Side Maximum: 
the maximum size of the shortest side of the room.

### Longest Side Minimum: 
the minimum size of the longest side of the room.

### Longest Side Maximum: 
the maximum size of the longest side of the room.

### Generate: 
click this when you are ready to generate the dungeon.  Keep in mind that any preexisting dungeon will be overwritten.

### Delete: 
delete the dungeon that has already been generated.

### Walls Occupy Corners: 
some tile based systems (especially in 3-dimensional tile systems) need corners and walls to occupy the same tile space.  Check this box to enable that feature.

### Floors Folder, Ceilings Folder, Walls Folder, Corners Folder: 
these reference the folder names that are in the "Resources" folder.  Only use this if you decide the change the names of those folders.  It is recommended to leave this alone.

### floor variability: 
you have the option of choosing different floor tiles for the same room.  This field controls how many different tiles any single room will use from the "Floors" folder.  This number should not exceed the amount of prefabs in the "Floors" folder.

### wall variability: 
you have the option of choosing different wall tiles for the same room.  This field controls how many different tiles any single room will use from the "Walls" folder.  This number should not exceed the amount of prefabs in the "Walls" folder.

### ceiling variability:
you have the option of choosing different ceiling tiles for the same room.  This field controls how many different tiles any single room will use from the "Ceilings" folder.  This number should not exceed the amount of prefabs in the "Ceilings" folder.

## Offsets: 
offsets are a global adjustment of all the tiles of a certain group (left walls, ceiling, floor, etc.)  This is used to help compensate for different modular prefab systems with varying pivots.

### Tile Instantiator Offsets:
-Tile Offset: Tile Offset is an adjustment (of the floors and ceilings) in grid coordinates that offset the tile.  This is used to help compensate for modular prefab assets with varying pivots.

### Wall Instantiator Offsets:
-Forward Wall Offset: the walls facing the forward side of the dungeon in world orientation.
back Wall Offset: the walls facing the back side of the dungeon in world orientation.
left Wall Offset: the walls facing the left side of the dungeon in world orientation.
right Wall Offset: the walls facing the right side of the dungeon in world orientation.

### Corner Instantiator Offsets:
-Forward Left Corner Offset: the corners facing the forward left corner of the dungeon in world orientation.
Forward Right Corner Offset: the corners facing the forward right corner of the dungeon in world orientation.
Back Left Corner Offset: the corners facing the back left corner of the dungeon in world orientation.
Back Right Corner Offset: the corners facing the back right corner of the dungeon in world orientation.



### The following images are from the current version of the terrain generator that is using user assets.
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/pic1.png)
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/pic2.png)

### The following images are from older versions of the terrain generator, which will require some value manipulation in the code to achieve. 
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/UnityDetail11.png)
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/UnityDetail20.png)
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/UnityDetail22.png)
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/UnityDetail23.png)
![Procedural Terrain Generator ](https://github.com/tyler23456/Procedural-Terrain-Generation/blob/main/Diagrams/UnityDetail24.png)
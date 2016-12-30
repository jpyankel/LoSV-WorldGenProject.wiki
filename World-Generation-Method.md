# World Generation Method
The world is split up into several "biomes" called [ZoneTypes](). These ZoneTypes define what kind of [Zone]() can spawn in that location.

## World Requirements (for our project)
The world needs to have random Zones - some of which are mandatory [StoryZones](), the rest are filled with random [FillerZones]() or [UniqueZones]().
The world has to keep track of a day/night cycle.
The world needs a name identifier for save data purposes.
The world must track all players' last positions before disconnecting.

The basic list of steps we will take to generate a world with these requirements is:
1. Create a new 2D List of Zones.
2. Pick random starting points for each ZoneType.
3. Grow each of these ZoneTypes at their own respective priority and rate until all Zones have a defined ZoneType.
4. Apply a randomized cutting of zones at the edges of the world to create a continental look.
5. Assign StoryZones in their respective ZoneTypes.
6. Fill in the rest of the Zones with FillerZones or UniqueZones based on ZoneType.
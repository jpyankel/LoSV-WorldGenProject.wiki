Tile suffixes are the naming convention the default implementation uses when searching to complete a reference to any given ZoneList. These suffixes are:
* _Mandatory
* _Filler
* _Unique

In the Default Implementation, ZoneLists are named by the following naming convention:

[Biome Name]_["Mandatory", "Filler", or "Unique"]

A Resources folder filled with ZoneLists might often look like this:
- Grasslands_Mandatory
- Grasslands_Filler
- Grasslands_Unique
- OtherBiomeName_Mandatory
- OtherBiomeName_Filler
- OtherBiomeName_Unique
...etc.

When loading a world, the default interpreter makes decisions on what tile to load based on the currently iterated ZoneData's z_ZoneFunction attribute. The ZoneFunction attribute is saved with the tile's data upon finishing world generation and points to the specific use of that zone - also indicating "from what ZoneList" this zone's PrefabIndex should be applied to just before instantiation and rendering.

## Mandatory Zones
Mandatory ZoneLists (using suffixes of "_Mandatory") contain references to the individual prefabs belonging to zones with ZoneFunction of "Mandatory". A mandatory ZoneFunction indicates a zone that should always be loaded in a world (usually for some story-important reason). These zones are recognized by the example interpreter, but in the default implementation, receive no special treatment differing from Filler or Unique Zones.

## Unique Zones
Unique ZoneLists hold prefab references to zones of the ZoneFunction "Unique". During world-gen, there is a random chance that any ZoneData that would be given the "Filler" designation will be given the "Unique" ZoneFunction instead. If this happens, the ZoneData will be assigned a prefabIndex to a zone in the "ZoneList_Unique" that has not been used before; this ensures that "Unique zones" are in-fact, unique.

## Filler Zones
Filler ZoneLists are the most basic of ZoneLists: They hold prefab data that can be reused over and over again by any ZoneData marked as "Filler."

## Additional Notes
See the ExampleScene and Example Resources Folder for more info on how the implementation is supposed to look.
Loading ZoneLists can be done through `Resources.Load()`. The example implementation is as follows:

    private void Start () {
        foreach (ZoneType zType in zoneTypesList.zoneTypes) {
            mandatoryZoneList.Add(zType, (ZoneList)(Resources.Load(zType.name + "_Mandatory") as ScriptableObject));
            fillerZoneList.Add(zType, (ZoneList)(Resources.Load(zType.name + "_Filler") as ScriptableObject));
            uniqueZoneList.Add(zType, (ZoneList)(Resources.Load(zType.name + "_Unique") as ScriptableObject));
        }
    } 

These references are then fed to the WorldManager.Generate() function.

You can modify the parameters of Resources.Load to better suit your folder structure. However, if using the default implementation, remember to create ZoneLists with the naming format:

## Naming Format
[Biome Name]_["Mandatory", "Filler", or "Unique"]

The suffix used changes the functionality of that ZoneList when it is loaded; see [Tile Suffixes](https://github.com/JYandev/LoSV-WorldGenProject/wiki/Tile-Suffixes) for more specific definitions of these terms and their purposes.

## Step by Step Creation of a new ZoneType ("Biome")
Here is how to create and implement your own new ZoneType (Assuming you have prefabs for your new "biome"):
  1. Go to "Create/ZoneTypesList".
  2. Name that list, and drag it into the inspector slot, "Zone Types List", of GameManager.
  3. Go back and add the name and growth priority of your new ZoneType.
  4. "Create/ZoneList"
  5. Name this ZoneList according to the naming format specified in the last section.
  6. Edit and add any prefabs you wish to the ZoneList you just named.
  7. Place this ZoneList in a folder called "Resources" at the root of "Assets" folder (e.g. "Assets/Resources").

## Additional Notes
The reason we have decided to use Resource.Load for our project is to help manage what zones we have loaded into memory at any point in time. By grouping and then loading specific containers of zones, we can better manage our memory usage.

For your custom implementation, you do not have to use Resources.Load at all; in fact, you could simply reference the prefabs in each of your ZoneLists, and then assign the ZoneLists to be read by your implementation directly via inspector.

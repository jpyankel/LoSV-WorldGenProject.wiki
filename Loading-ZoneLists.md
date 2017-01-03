Loading ZoneLists is done through `Resources.Load()`. The example implementation is as follows:

    private void Start () {
        foreach (ZoneType zType in zoneTypesList.zoneTypes) {
            mandatoryZoneList.Add(zType, (ZoneList)(Resources.Load(zType.name + "_Mandatory") as ScriptableObject));
            fillerZoneList.Add(zType, (ZoneList)(Resources.Load(zType.name + "_Filler") as ScriptableObject));
            uniqueZoneList.Add(zType, (ZoneList)(Resources.Load(zType.name + "_Unique") as ScriptableObject));
        }
    } 

You can modify the parameters of Resources.Load to better suit your folder structure. However, if using the default implementation, remember to create ZoneLists with the naming format: [Biome Name]_["Mandatory", "Filler", or "Unique"]. The suffix used changes the functionality of that ZoneList when it is loaded; see [unfinishedpage]() for more specific definitions of these terms and their purposes.
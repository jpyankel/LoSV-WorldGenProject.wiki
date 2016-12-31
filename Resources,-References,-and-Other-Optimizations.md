## ZoneTypesList and Resource Management
[ZoneTypesList]() does not feature references to the many [ZoneLists]() we have created and filled with Prefab References. This is done for two reasons:
 1. Dictionaries cannot be serialized and shown in the inspector for easy access (we could create a serializable dictionary-like class, however).
 2. When we load the ZoneTypesList just to see what kinds of [ZoneTypes]() we have, we don't want to load every single prefab reference into memory with it.


# LevelLoading 
This manages the loading of levels instead of Unity's scene management. This allows the use of a working loading screen and can hide loading assets in the scene. Loading is asynchronous.



## Variables / Data Types



### loading (bool)
This is true when loading a scene.

---

### overideAll (bool)
Overrides the loading system by locking it out, this is useful to prevent loading.



## Functions



### LoadMainMenu
This loads the scene with the build index of 1. This should be the main menu scene and nothing else.

---

### LoadScene (int indexNumber)
Loads the scene with the build index and unloads the current scene.

---

### LoadScene (string mapName)
Loads the scene with the scene's name and unloads the current scene.

---

### Reload
Reloads the current scene, useful for checkpoints.

---

### GetSceneLoadProgress: IEnumerator
Updates the loading screen's information according to loading progress.



# TravelMapManager
This manages the travel board's UI.



## Variables / Data Types



### TravelMapCountryData (struct) _[Serializable]_
Used to store information about the black blocking image for countries.

|Name of variable|Type|Info|
|-|-|-|
|Name|string|The name of the country.|
|ID|int|The unique ID of the country.|
|CountryLockedImage|GameObject|The image that will cover the country if it is locked.|
|Hubs|GameObjects array|All the hubs in the country. used to hide them if the country is locked.|
|IsUnlocked|bool|Used to check if the country is accessible or not.|

---

### travelMapCountryData (TravelMapCountryData) (Array)
Used to set the variables in the inspector rather than code so the designers can change them.



## Functions



### LoadLevel
> [!CAUTION]
> Not used. Not implemented.

---

### OpenUI
Opens the travel board UI.
Does this by setting the UI game object active state to true.

---

### CloseUI
Closes the travel board UI.

---

### HideHubs (TravelMapCountryData countryData)
Hides the hubs that are in the country data.

---

### ShowHubs (TravelMapCountryData countryData)
Shows the hubs that are in the country data.

---

### UpdateCountries
This checks if any countries are unlocked, if so, then it will show the hubs.

> If someone can make it hide hubs when the country is locked.

---

### UnlockCountry (string name)
Unlocked the country with the given name.

---

### UnlockCountry(int id)
Unlocked the country with the given UID.



# ScrollZoom
Allows the player to scroll to zoom in on the travel board.



# LevelExit
This is attached to the level exit object. Allows the player to leave the level (NOT HUBS).



# Functions



### OnWantingToLeave
Loads the hub the level is a part of when triggered.



# STATIC LevelData
Stores the data of each scene. This is how levels and hubs are linked.


## Variables / Data Types



### LevelType (enum)
Whether the scene is a Hub or a Level.

|State|int|
|-|-|
|Hub|0|
|Level|1|

---

### IDKey (struct) _[Serializable]_
The 2 ints that make a UID for the scene. The first number represents what hub the scene is from, and the second int is the UID in that hub (-1 for hub, do not use 0 for anything).

|Name of variable|Type|Info|
|-|-|-|
|FirstID|int|The hub this scene belongs to.
|LastID|int|The UID of the scene in that hub, -1 is a hub. 1 and above is a level ("Sub-level of the hub").



#### ToString
```
$"[{FirstID}, {LastID}]"
```



#### GetHashCode
Returns a unique hash depending on the key. 1,1 == 1,1 but 1,2 != 1,1 and 2,2 != 1,1 as they are different.



#### Equals (object obj): bool
Returns if the object is the same value as this.



#### ShiftAndWrap (int value, int key): int
honestly, I have no clue. You shouldn't need to worry about this unless you are changing how the IDKey works.

---

### LevelInfo (struct) _[Serializable]_
The scene's (level or hub) data.

|Name of variable|Type|Info|
|-|-|-|
|levelType|LevelType|The type of the scene, either level or hub.|
|Key|IDKey|The UID of the scene.|
|Name|string|The name of the scene.|
|First|string|Scene type as a string, either Hub or Level.|
|Last|string|The name of the location.|

---

### STATIC Dictionary<IDKey, LevelInfo> AllLevels
The data of all scenes / levels / hubs in the game. This list does NOT auto-generate, YOU must update this with the game.

#### Example of adding another scene

Make sure the UID is the same and unique to this scene only.
Hubs have the second key as -1. Do not use 0 at all, they are tutorial levels 🐈.

```
{
	new IDKey(1,4),
	new LevelInfo(LevelType.Level, 1, 4, "Level_1.4_Example", "Level", "Example")
}
```



## Functions



### STATIC GetlevelByName (string name): LevelInfo (nullable)
Returns the level info if the scene name exists in the data list. The name has to be the scene name in the files, otherwise grab whoever added the scene to the list and tell them off.



### STATIC GetLevelByKey (IDKey key): LevelInfo (nullable)
Returns the level info of the level that matches the IDKey, if there are two, I do not know what will happen.



### STATIC GetLevelByKey (int firstID, int lastID = -1): LevelInfo (nullable)
Just turns the given ints into an IDKey and searches the data list.



### STATIC GetLevelNameByKey (IDKey key): string (nullable)
Used to get the scene name of a level with the given IDKey. This is why it is important to put the scene name in the level info in the data list.



### STATIC CheckIfKeyExsists (IDKey key): bool
This checks if there is a level with the given key, if so, it will return true.



# Level
This is the level icon on the travel board, it just allows the player to click on the icon and load the level.



# Hub
This is the hub icon on the travel board, it just allows the player to click on this and load the hub.

---

```
      _                 _ _                     
     | |               (_) |                    
   __| | ___  _ __ ___  _| |__  _ __ ___  _ __  
  / _` |/ _ \| '_ ` _ \| | '_ \| '__/ _ \| '_ \ 
 | (_| | (_) | | | | | | | |_) | | | (_) | | | |
  \__,_|\___/|_| |_| |_|_|_.__/|_|  \___/|_| |_|
```

[[Back to top]](https://github.com/Extrixi/demonstrator/wiki/Level-Loading---Travel-Board/_edit#levelloading)
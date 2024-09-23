# SaveManager
This manages the save file of the game (currently only supports one save file).



## Variables / Data Types 



### savegame (string)
This is used to access the saved file with that name. You can use this to make a system to use different save files.



## Events



### onSave and GameSaveInvoke()
This is triggered when the save manager saves the game. This is good to check the saved data. 

> [!CAUTION]
> DO NOT use this as a listener to change data in the saved data as it would have already been saved. Also don't listen to this event or onLoad and ForceSave the game, you will loop the system.

GameSaveInvoke just invokes the event.

---

### onLoad and GameLoadInvoke
This is triggered when the saved files are loaded from storage. This is good to set variables when the save file is read from.

> [!TIP]
> onSave is NOT related to loading and vice versa.



## Functions



### ForceSave
This forces the save manager to save the saved data into storage. (a file in app data).

---

### ForceLoad
reads and decrypts the saved file and stores it in memory.

---

### DeleteSave
Deletes the save file and saves a new blank save to both memory and to file.



# SaveData
The variables that will be written into the save file. This is a singleton and you can update and access the variables from that.



## Variables / Data Types



### STATIC current [Singleton]
SaveData.current.{ANY VARIABLE IN SAVE DATA} is how to access the variables.

---

### CurrentLevelKey (IDKey)
The hub the player loaded last.

---

### CountryData (Dictionary<string, bool>)
Country data so if the player unlocks an area, they will unlock it forever.

> [!WARNING]
> Not currently used / working with countries on travel board. This was planned to be working but never got the time.

---

### Quests (Dictionary<int, QuestManager.QuestInfo>)
All the quests and their states.

> [!IMPORTANT]
> This is a terrible way of doing this as it loads all the quests. It was planned to change it so only quests that had data changes got added and complete quests were removed / ignored.

---

### PinnedQuests (int array)
Stores the pinned quests.



## Functions



### ToString
Make sure to update this if you add new variables to the save data. It is needed for debugging and decrypting the save file.

```
string textToDisplay = "";
		
	textToDisplay += "Current Level " + CurrentLevelKey.ToString();
	
	textToDisplay += $"\n";
	
	
	
	textToDisplay += $"\nDictionary<string, bool> CountryData\n{{";
		
	foreach (string Country in CountryData.Keys)
	{
		textToDisplay += $"\n	{{{Country}, {CountryData[Country].ToString()}}}";
	}
		
	textToDisplay += $"\n}}\n";
		

	textToDisplay += $"\nDictionary<int, QuestManager.QuestInfo> Quests\n{{";

	foreach (int quest in Quests.Keys)
	{
		textToDisplay += $"\n	{{{quest}, {Quests[quest].ToString()}}}";
	}

	textToDisplay += $"\n}}\n";



	textToDisplay += $"\nArray<int> Pinned Quests\n{{\n";

	foreach (int pin in PinnedQuests)
	{
		textToDisplay += $" {pin},";
	}
		
	textToDisplay += $"\n}}\n";
	
	
	
	return textToDisplay;
```



# SaveDy and UIForSaveDy (Editor only)
SaveDy is used to debug the save file and allows you to decrypt the save file and save the result to a new file in the save files folder.
UIForSaveDy generates 2 buttons for the inspector, hence why it is editor only. DecriptSave and DeleteSave.



## Functions



### DycriptSave
Deycrpts the save file and saves the results to a new text file in the save file folder.

---

### DeleteSave
Deletes the save file.

> [!CAUTION]
> DO NOT use debug classes for use in shipped code, you will doom yourself and cause null errors as debug classes can have missing data when in a build.



# OverideSaveData
Another debug class, this just allows you to change variables in the save file, but you will need to any variables that are not there.



# SerializationManager



## Functions



### STATIC Save (string saveName, object saveData): bool
Encrypts the save file and writes the result into the file.

Uses binary encryption.

Returns the result if the save was successful.

---

### STATIC Load (string path): object
Reads the saved file and decrypts it.
It returns the decrypted result.

---

### STATIC GetBinaryFormatter: BinaryFormatter
The encryptor / decryptor.
You can use surrogates to add more variable types.


# Surrogates
There are currently two.

Quanternion and Vector3.

Any other you need, you will have to make.

---

```
      _                 _ _                     
     | |               (_) |                    
   __| | ___  _ __ ___  _| |__  _ __ ___  _ __  
  / _` |/ _ \| '_ ` _ \| | '_ \| '__/ _ \| '_ \ 
 | (_| | (_) | | | | | | | |_) | | | (_) | | | |
  \__,_|\___/|_| |_| |_|_|_.__/|_|  \___/|_| |_|
```

[[Back to top]](https://github.com/Extrixi/demonstrator/wiki/Quest-System#questmanager)
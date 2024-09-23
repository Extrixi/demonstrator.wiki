> [!WARNING]
> This system (mainly the storage of all quests in the game in memory) cannot support this game in the future. The plan was to make each hub contain all the quests on a file and only add the quests to memory when they were accepted. I don't know if this game will be maintained, worked on, or revisited, but I want to leave a message in case.



# QuestManager
The quest manager gives you the ability to interact with the quests and to save them.



## Data Types



### QuestState (enum) _[Serializable]_
This is the current state of the quest. It can be in 4 states.

|State|int|
|-|-|
|Hidden|0|
|Avalible|1|
|Accepted|2|
|Completed|3|

---

### QuestInfo (struct) _[Serializable]_
This is the quest itself. This has all the information of the quest.

|Name of variable|Type|Info|
|-|-|-|
|UID|int|This is the unique ID of the quest.|
|Name|string|The name of the quest for display purposes.|
|Hub|int|The UID of the hub you can accept the quest from. For use with a quest board.|
|Tasks|string array|Used to give the player information for the task to do.|
|CurrentProgress|int|The progress of the quest is represented by whole numbers like steps. 0 for task 0 in Tasks.|
|State|QuestState|The state of a quest, used for checks.|

#### ToString
```
$"[ {{ID = {UID} }}, {{ Name = {Name} }}, {{ Hub = {Hub} }}, {{ Messages = {Tasks.ToString()}}}, {{ Progress = {State.ToString()} }}, {{ CurrentState = {CurrentProgress} }} ]"
```

#### Clone
Returns a new QuestInfo with the same details, this is used to copy the quest data to another quest.

---

### QuestData (Dictionary<int, QuestInfo>)
This is a dictionary that contains all of the quests. This is done so they can be called.
> [!NOTE]
> This was meant to be used differently, I just did not have the time 😞.

---

### PinnedQuests (int[3])
This is an int array of a max of 3 items. This is used to store pinned quests.

> [!IMPORTANT]
> Do not modify this array, please use the PinQuest(int UID) and UnPinQuest(int UID).



## Events



### onPinsUpdated and OnPinsUpdatedInvoke()
onPinsUpdated is called when the pinned quests in the array are updated. This is useful to use if you only want to update something when pins are updated. If you are checking in Update if a specific quest is pinned, something has gone very wrong.

OnPinsUpdatedInvoke() is used to invoke the update when you update the pins. Only use this if you are modifying the pinned quest array and not using any functions built in.



### onQuestsUpdated and OnUpdateQuests()
onQuestsUpdated is called when any quest receives a change. A UID is passed in so you can check if a specific quest was updated instead of checking all. This would depend on the use case.



## Functions



### UpdateQuest
This has 4 overloaded methods you can use.
This will trigger the onQuestsUpdated event.


---


> [!WARNING]
> Depreciated - Do not use this method, please use other methods provided.

> ### (int uid, QuestInfo questInfo)
> You pass in the UID of the quest you want to update and the quest info you want to update. 

> [!TIP]
> This will override the quest info of a quest, this includes the UID as well, so make sure to keep the UID the same.


---


> ### (QuestInfo questInfo)
> You can just pass in the quest info as it contains the UID and the data you want to update with.

> [!TIP]
> This will override the quest info of a quest, this includes the UID as well, so make sure to keep the UID the same.


---


> ### (int uid, QuestState state)
> You pass in the UID of the quest you want to update and the new quest state.

---

> ### (int uid, int currentProgress)
> You pass in the UID of the quest you want to update and the new progress as an int.  

---

### AcceptQuest (int uid)
This accepts the quest and updates the state accordingly.
This will trigger the onQuestsUpdated event.  

---

### GetQuestInfo (int uid): QuestInfo (nullable)
This attempts to get the quest and returns the quest info. Be careful as the quest info can be null.  

---

### STATIC CopyQuests (Dictionary<int, QuestInfo> dataToCopy, ref Dictionary<int, QuestInfo> Target)
Copies data from one dictionary to another without passing a reference to one. (No point as the default / original copy of the quests are STATIC)  

---

### STATIC GetTask (QuestInfo quest): string (nullable)
Returns the task display of the quest.    

---

### CompleateQuestTask (int questUID)
This changes the quest's state to complete.
This will trigger the onQuestsUpdated event.  

---

### PinQuest (int questUID): bool
Pins the quest by adding it to the pinned quest array, if the array is full, it will automatically put this quest first and move the rest down.

This returns true if it was successful in pinning the quest.  

---

### UnPinQuest (int questUID)
Unpins the quest and opens the slot. 

This will trigger the onPinsUpdated event.

> [!IMPORTANT]
> This does not move the items up, it will only set the slot it was at to -1.  

---

### CheckQuestIsPinned (int questUID): bool
This checks to see if the quest with the UID is already pinned. used in PinQuest to prevent multiple pins of the same quest.  

---

### GetQuestsForHub (int HubID): List<QuestInfo>
Returns the quests that are for the specific hub and only if they are not accepted.  



# DisplayQuests
This is attached to the player. This displays the current task of any pinned quests to the player while playing.    



# QuestBoard
This manages the UI for the quest board object in the game world. (Can only be one).



# QuestBoardItem
This is attached to a quest board item object.

This is to manage the text displayed on the quest on the quest board UI. It also has a button that accepts the quest.



# QuestDataSheet
This is where all the core quests are stored. This is for all quests in the game.

> Was planning to redo this a little.

This is the Dictionary of int QuestUID for keys and QuestInfo for the data.

public static Dictionary<int, QuestInfo> QuestDefualt = new Dictionary<int, QuestInfo>()

## Example of how to add another quest.
Just add another one of these.

    {2, new QuestInfo(2, "Q_2H_1", 0, new string[] { "Task 1", "Task 2" })},

Remember to change the key to the next number. So if there are 9 quests, the next one will be 10.


# QuestItem
This is for use of the Quest UI for the player. This is to display the quest item in the player's quest UI of accepted quests. They can pin the quest and unpin them.



# QuestTask
This is a component that can be added to any object, this has some Unity events so you can attach other scripts to the events. This just triggers 3 events.

* OnQuestTaskReadyToDo
  * This will trigger if the quest task is ready for the player to do.

* OnQuestTaskCompleate
  * This will trigger after a task is complete.

* OnQuestTaskAlreadyCompleate
  * This will trigger if the task was already complete (the check is run once at Start() ).



# QuestTrackerUI
This manages the player's quest UI, if the player presses `N` then the UI will open. Use `N` to close.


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
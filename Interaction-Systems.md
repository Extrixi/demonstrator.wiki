# InteractionManager



## Variables / Data Types



### MaxInteractionDistance (float)
The max range the player can interact from.



## Functions



### SelectClosetItem (List<Transform> InteractableItemsTransform)
Gets the closest interactable item by comparing the distance between the currently closed object and the next object.

---

### GetNearbyInteractableItems (out List<Transform> InteractableItemsTransform, float maxInteractionDistance)
Gets all interactable objects in a radius (determined by MaxInteractionDistance ) from the player. This is passed out into a list.

---

### SelectItem (Transform itemToSelect)
Chaches a ref to the interactable item and tells it that it is selected.

---

### DeSelectItem()
Tells the interactable item it is no longer selected and removes the reference to the object.



# interface IInteractable



## Variables / Data Types



### InteractionHint (string)
This is used to display a message to the player when the item is selected.



## Functions



### OnInteract
Used when the player presses E and this item is selected.



### OnSelect
used when the InteractionManager selects this object.



### OnDeSelect
used when the InteractionManager deselects this object.



# InteractableObject _[Requires(Outline)]_



## Variables / Data Types



### OnInteractEvent (UnityEvent)
An event you can use to add other scripts in the inspector.



### OutlineColour (Color)
The color of the outline indicates to the player that this object is selected.



### OutlineWidth (float)
The width of the outline when this object is selected.



### HintText

> [!WARNING]
> Not used.



### InteractionHint


> [!WARNING]
> Not used.



## Functions



### OnInteract
from the interface, this invokes the OnInteractEvent event.



### OnSelect
Sets the outline to be the specified color and sets the width to the desired amount.



### OnDeSelect
Sets the outline to 0 so it is hidden.

---

```
      _                 _ _                     
     | |               (_) |                    
   __| | ___  _ __ ___  _| |__  _ __ ___  _ __  
  / _` |/ _ \| '_ ` _ \| | '_ \| '__/ _ \| '_ \ 
 | (_| | (_) | | | | | | | |_) | | | (_) | | | |
  \__,_|\___/|_| |_| |_|_|_.__/|_|  \___/|_| |_|
```

[[Back to top]](https://github.com/Extrixi/demonstrator/wiki/Interaction-Systems#interactionmanager)
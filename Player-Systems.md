# PlayerManager
Give you the ability to enable and disable the player SAFELY. Do not deactivate the player holder, otherwise, scripts needing player access cannot get it.



## Variables / DataTypes



### STATIC Instance (Singleton)



## Functions



### LockPlayer (bool isLocked)
Locks both the player's movement and look. isLocked = true will lock it and false will unlock it.

---

### LockPlayer (bool lookLock, bool movementLocked)
Allows you to independently lock one of the two scripts.

---

### SetEnabledPlayer (bool isEnabled)
Activates the player model and camera, false will hide / deactivate both the player model and camera.

---

### SetEnabledPlayer (bool isPlayerVisible, bool isCameraEnabled)
Allows you to enable parts of the player as well as disable them.



# MovementController

> TODO



# LookController
Gives the player the ability to look around.



## Variables / Data Types



### IsEnabled (bool)
If this is false, then the camera will be disabled, and if true, the camera will be enabled.

---

### IsLocked (bool)
If this is false, then the player cannot look around, and if true, then they can look around.

---

### Sensitivity (float)
The sensitivity of the mouse.

> [!IMPORTANT]
> Have the sense be loaded from save data.



# SkatingAudioManager
Plays the skating SFX. Only plays if the player is moving and is grounded.
The audio pitch will change according to speed.



# GrindSystem
Manages the grinding of the player using splines.

> [!IMPORTANT]
> There is a bug where the player cannot jump onto the rail's end, otherwise, they will be immediately dismounted.



## Variables / Data Types



### Threshold (float)
How close does the player need to be at the end before they are dismounted.

---

### IsGrinding (bool)
Used to only run code when the player is currently grinding. This is used in other scripts as a check.

---

### MinGrindSpeed (float)
The minimum speed on the rail, if the player is too slow, they will be sped up to this speed.

---

### YOffset (float)
Adjusts the height where the player is on the spline. 1 is perfect for 2 a high player.

---

### RerailDelayTime (float)
How long to wait before enabling the player to use rails again.



## Functions



### StartGrind (SplineContainer splineComp)
Snaps the player to the grind rail, disables the movement controller and only allows the player to grind.

---

### StopGrinding()
Stops the grinding, and returns all control to everything that was disabled.

---

### StopGrindingIEnumerator: IEnumerator
This is for delaying the re-mount of the rail.

---

```
      _                 _ _                     
     | |               (_) |                    
   __| | ___  _ __ ___  _| |__  _ __ ___  _ __  
  / _` |/ _ \| '_ ` _ \| | '_ \| '__/ _ \| '_ \ 
 | (_| | (_) | | | | | | | |_) | | | (_) | | | |
  \__,_|\___/|_| |_| |_|_|_.__/|_|  \___/|_| |_|
```


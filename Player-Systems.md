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
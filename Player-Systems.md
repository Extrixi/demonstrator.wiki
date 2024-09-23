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



## Varibles / Data Types



### IsEnabled (bool)
Whether to show the player model or not.

---

### IsLocked (bool)
Whether the player can move or not.

---

### MaxAccelerationSpeed (float)
The max speed the player can get using W and S. There is no speed cap.

---

### _accellerationRate (float)
How fast the player will reach the max speed.

---

### _deaccellerationRate (float)
How fast the player will deaccelerate.

---

### _minimumStopSpeed (float)
How slow the player must be before removing all momentum.

---

### _turnForce (float)
> [!WARNING]
> Deprecated, this is not used. A fragment from the previous system.

---

### _maxTurnSpeed (float)
The turning speed at max speed.

---

### _minTurnSpeed (float)
The turning speed at no / very slow speed.

---

### _airTurnSpeed (float)
The turn speed in the air.

> [!WARNING]
> Turning in the air is disabled.

---

### JumpForce (float)
The force to apply to the player to make the jump. Adjusting this will effect how high the player will jump.

---

### _groundRaycastHeight (float)
Don't change this unless the player is hovering quite a lot. Changes the length of the ray cast into the ground.



## Functions



### GroundCheck
Sets the isGrounded (bool) depending on if the player is grounded (the ray cast detects something) and stores the hit.

---

### SlopeCheck
This checks if the player is on an angled surface. This sets the _onSlope (bool) variable.

---

### RotatePlayerWithSlopeAngle
Rotates the player along the surface. This requires the hit to not be null.

> [!IMPORTANT]
> Was planning to make rotating smooth rather than just snapping. Again, never got the time.

---

### HandleJumping
handles input and physics of jumping.

The jump key is... (pause for dramatic effect)... Space.

> [!IMPORTANT]
> I was going to base the upward angle on the surface the player is on.

---

### STATIC GetInputAsVector3: Vector3
Returns the W A S D keys as a vector3. The X axis is A and D, while the Z axis is W and S.
Right and forward is 1 and left and back is -1.

---

### MovePlayerZAxis (float zAxis)
Moves the player according to the Z axis of the input.
1 - forward, 0 - nothing, -1 - backward.

---

### AccelerateInDirection (Vector3 direction, float targetSpeed, float accellerationRate)
Applies a force in the target direction.
Vector is calculated like this:
```
((direction.normalized * targetSpeed) - _rb.velocity) * accellerationRate
```

---

### DeacceleratePlayer (float deaccellerationRate, float minimumStopSpeed)
Slows down the player by applying a revers force to the player.

> [!WARNING]
> Not currently being used.

---

### RotatePlayer (float xAxisOfMovement)
Turns the player according to the X axis of the input.

---

### CalculateTurnSpeed
sets _currentTurnSpeed to a value based on speed.

Math:
```
Mathf.Lerp(_maxTurnSpeed, _minTurnSpeed, _rb.velocity.magnitude / MaxAccelerationSpeed)
```

---

### AlignMomentumWithSkateboard
Turns the 3d movement axis into a 1d movement axis.
The player can be moving in any direction so it only makes sense to have only forwards and backward be valid because we are on a skateboard.
This just sets the velocity either forward or backward depending on the close vector being forward and backward, this uses a dot product calc.

> [!IMPORTANT]
> Was going to only keep any velocity that was aligned with the skateboard but never got around to do that.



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

[[Back to top]](https://github.com/Extrixi/demonstrator/wiki/Player-Systems#playermanager)
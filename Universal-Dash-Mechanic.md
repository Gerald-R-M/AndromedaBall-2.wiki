# Universal Dash Mechanic
Every character can dash! Here's how it works:
## Overview
* The dash mechanic is triggered by an input labeled in the Input Manager as "Px_Dash" where x=Player Number (e.g 1, 2,etc.)
   * As of this writing, "P1_Dash" is spacebar but that's subject to change

* Once triggered, the "Dash" script attached to the player prefab checks the player's current state. If the state is a state that would allow them to start dashing (as of right now, that's "Idle" and "Moving" or 0 & 1 in the "States" array) and if so, begins the dash.

* At this point, two things start to happen:
   * The "Dash" script tells the Player prefab's character controller to move in the given direction at the speed determined by both the `dashPeakSpeed` variable and the AnimationCurve in the inspector
   * The "dash" animation begins to play in the Player prefab's Animator. Within this animation are Events that enable and disable the hitbox at set points during the animation.
* Once the dash has been running for the length specified by the `dashTime` variable, the player's speed is returned to their base speed value and their state is set back to Idle (0).

## Dash Script Inspector
This is an explanation of each editable field within the Dash script.

![image](https://user-images.githubusercontent.com/35341564/185491767-ba2621d5-4a3f-4e01-a7b1-0bc7c99d9cf7.png)

### Hitbox
This is a reference to the box collider attached to the hitbox object found within the Player prefab. It should be at the bottom of the list below the root object.

![image](https://user-images.githubusercontent.com/35341564/185492303-8c46131f-eeab-48aa-ba01-dca00c16ae04.png)

### Lerp Curve
The "Lerp Curve" is a graph visualization of the player's acceleration and deceleration during the dash. Upon double-clicking the graph preview in the Inspector, this should show up:

![image](https://user-images.githubusercontent.com/35341564/185492989-bb7218bf-d1cf-456f-8223-3b300cf9150c.png)

In this window, you can edit the graph and in doing so edit the dynamics of the player's dash. The X-axis represents the time since the dash began, so the last point on your graph should be placed at the point (`dash_time`,0). For example, this character's `dash_time` is 0.4, so the last point is located at (0.4, 0) on the graph. The Y-axis represents percentage of the maximum dash speed, so generally the biggest y-axis value you'll want is 1.

By double-clicking the curve, you can add another point to it. Each point can be moved by clicking and dragging, or by right-clicking the point and selecting "Edit Key" which allows you to input specific values to the point. This is useful for setting your first and last points, as you can specify exactly (0,0) and (`dash_time`,0) easily.

Your graph can be further edited by messing with the tangents on each point. Every point has tangents that can be clicked and dragged to change the way the graph enters and exits the point. Right-clicking the point gives you further options that alter how the tangents work, feel free to fool around with them to get familiar with what exactly they do. I generally set my tangents to "free" to get the most leeway possible with editing how they work. Please note that the way your curve looks between two points is influenced by both the right tangent of the first point of the curve and the left tangent of the last point of the curve, so you may have to edit both of these tangents to get your curve looking the way you want it.

### Dash Peak Speed
This float value represents the maximum speed your Player prefab will reach during the dash. This value is multiplied by the y-value on the Lerp Curve corresponding to the current amount of time lapsed since the dash began. For example, 0.35 seconds since beginning the dash, the Player's current speed will be (`dashPeakSpeed` * 0.35), which in this Player's case would result in a speed of 14.85.

### Dash Time
This float value represents how long (in seconds) the dash will last. **Note:** please decide this value **before** altering the Lerp Curve, as you will manually have to set the final point on the curve as your `dashTime` value. It will not do it for you.

### Force
This float value represents how much force will be applied to the ball upon collision with your hitbox object.

## Dash Animation
Each character will have a unique animation that will play during their dash, but there's something important that's constant among all dash animations

![image](https://user-images.githubusercontent.com/35341564/185497002-ec4d6592-05bb-4f8e-b6fa-f38263f57032.png)
The small icons I've circled in red in the above image are called "animation events." These are points you can place at any point during the animation that will run a method that you attach to it at the point it's placed at. This makes it really easy to specify the portion of the dash animation in which the hitbox is active. By clicking the button circled in blue, you are able to add animation events to the timeline which can then be dragged to a desired point. While an animation event is selected, the inspector should display a drop-down menu that allows you to select which method is run upon the animation event's activation. 

![image](https://user-images.githubusercontent.com/35341564/185497576-ca9f1ac4-6aaa-4c53-9e34-b2c9e7b1e761.png)

Select "EnableHitbox()" for the event at the point you want the hitbox to be activated, and "DisableHitbox()" for the event at the point you want the hitbox to be deactivated.

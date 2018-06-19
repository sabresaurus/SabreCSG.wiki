Brushes can be turned into Volumes. A volume could be a trigger, an area with a strong wind, a body of water, a loading zone or anything else you want.

<p align="center"><img src="images/brush-volumes/brush-volumes-intro-1.gif" /></p>
<p align="center"><i>Two physics volumes pushing a cube around</i></p>

# Creating Volumes

Select a primitive brush like a "Cube Brush (2 x 2 x 2)" and in the mode of "Add" or "Subtract" set the brush to "Volume". You will see a new section in the inspector where you can select and configure the volume type, for example the "TriggerVolume". Hit play and it works out of the box! No rebuild is necessary, this workflow makes it incredibly simple to create new volumes in any shape or size.

<p align="center"><img src="images/brush-volumes/brush-volumes-1.gif" /></p>
<p align="center"><i>Turning a brush into a volume</i></p>

You can change the brush mode back to "Add" or "Subtract", you can clip volumes in half, it all works like you'd expect.

# Physics Volume

The physics volume is able to manipulate rigid bodies that enter it. You could use it to build wind tunnels or zero gravity areas without writing a single line of code.

<p align="center"><img src="images/brush-volumes/brush-volumes-intro-1.gif" /></p>
<p align="center"><i>Two physics volumes pushing a cube around</i></p>

<br />

<p align="center"><img src="images/brush-volumes/brush-volumes-physics-1.png" /></p>
<p align="center"><i>The physics volume inspector</i></p>

### Force Types

|Force Type|Description|Method|
|---|---|---|
|Force|Adds a force to the rigid body.|[Rigidbody.AddForce](https://docs.unity3d.com/ScriptReference/Rigidbody.AddForce.html)|
|Relative Force|Adds a force to the rigid body relative to its coordinate system.|[Rigidbody.AddRelativeForce](https://docs.unity3d.com/ScriptReference/Rigidbody.AddRelativeForce.html)|
|Torque|Adds a torque to the rigid body.|[Rigidbody.AddTorque](https://docs.unity3d.com/ScriptReference/Rigidbody.AddTorque.html)|
|Relative Torque|Adds a torque to the rigid body relative to its coordinate system.|[Rigidbody.AddRelativeTorque](https://docs.unity3d.com/ScriptReference/Rigidbody.AddRelativeTorque.html)|

### Force Mode

|Force Mode|Description|
|---|---|
|None|Doesn't do anything, the option is disabled.|
|Force|Adds a continuous force to the rigid body, using its mass.|
|Impulse|Adds an instantaneous force impulse to the rigid body, using its mass.|
|VelocityChange|Adds an instantaneous velocity change to the rigid body, ignoring its mass.|
|Acceleration|Adds a continuous acceleration to the rigid body, ignoring its mass.|

### Force Space

|Force Space|Description|
|---|---|
|Relative|Rotates physical forces relative to the volume brush's rotation.|
|World|The physical forces are applied in world space.|

### Gravity Mode

|Gravity Mode|Description|
|---|---|
|None|Doesn't do anything, the option is disabled.|
|Enable|Enables gravity on the rigid body.|
|Disable|Disables gravity on the rigid body.|
|ZeroGravity|Disables gravity on the rigid body while inside the volume, enables it on exit.|
|ZeroGravityRestore|Disables gravity on the rigid body while inside the volume, restores the original gravity settings on exit.|

# Trigger Volume

The trigger volume calls Unity Events when colliders enter, stay inside of or exit the volume.

<p align="center"><img src="images/brush-volumes/brush-volumes-trigger-1.png" /></p>
<p align="center"><i>The trigger volume inspector</i></p>

For example, this trigger will have the "Main Camera", "Look At" the "Cube" while some collider is inside of the volume. This is called every frame and is a great way to create [a cinematic experience](https://twitter.com/Henry00IS/status/1008840117539262464) without writing any code:

<p align="center"><img src="images/brush-volumes/brush-volumes-trigger-2.png" /></p>
<p align="center"><i>An event that has the camera looking at a cube</i></p>

# Technical Overview

Primitive brushes must be convex. Unity's mesh collider with "Is Trigger" enabled requires meshes to be convex. This shared rule makes brushes a perfect candidate to define areas of space. The brush volumes generate a game object with a mesh collider trigger using the brush as the mesh.

Each volume type comes in two parts. The first part is an editor script that contains a custom inspector and code to add components to the built volume game objects (e.g. `Sabresaurus.SabreCSG.Volumes.TriggerVolume`, inherits from `Sabresaurus.SabreCSG.Volume`).

The second part is the component itself that will be active during play (e.g. `Sabresaurus.SabreCSG.Volumes.TriggerVolumeComponent`) which is an ordinary `MonoBehaviour` that receives `OnTriggerEnter` events by Unity because there is a mesh collider trigger.
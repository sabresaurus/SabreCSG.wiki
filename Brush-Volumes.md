Brushes can be turned into Volumes. A volume could be a trigger, an area with a strong wind, a body of water, a loading zone or anything else you want.

<p align="center"><img src="images/brush-volumes/brush-volumes-intro-1.gif" /></p>
<p align="center"><i>Two physics volumes pushing a cube around</i></p>

# Creating Volumes

Select a primitive brush like a "Cube Brush (2 x 2 x 2)" and in the mode of "Add" or "Subtract" set the brush to "Volume". You will see a new section in the inspector where you can select and configure the volume type, for example the "PhysicsVolume". Hit play and it works out of the box! No rebuild is necessary, this workflow makes it incredibly simple to create new volumes in any shape or size.

<p align="center"><img src="images/brush-volumes/brush-volumes-1.gif" /></p>
<p align="center"><i>Turning a brush into a volume</i></p>

You can change the brush mode back to "Add" or "Subtract", you can clip volumes in half, it all works like you'd expect.

# Volume Types

SabreCSG comes shipped with a couple generic use-case volume types. You can find more specialized volumes here:

**_Daniel Cornelius - SabreCSG Volume Addons - GitHub_ - [Visit](https://github.com/Kerfuffles/SabreCSG-Volume-Addons)**<br />
**_00Laboratories - Volumetric Audio for SabreCSG - Unity Asset Store_ - [Visit](https://assetstore.unity.com/packages/tools/audio/volumetric-audio-for-sabrecsg-127989)**<br />

## Physics Volume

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

## Trigger Volume

The trigger volume calls Unity Events when rigid bodies enter, stay inside of or exit the volume.

<p align="center"><img src="images/brush-volumes/brush-volumes-trigger-1.png" /></p>
<p align="center"><i>The trigger volume inspector</i></p>

For example, this trigger will have the "Main Camera", "Look At" the "Cube" while some rigid body is inside of the volume. This is called every frame and is a great way to create [a cinematic experience](https://twitter.com/Henry00IS/status/1008840117539262464) without writing any code:

<p align="center"><img src="images/brush-volumes/brush-volumes-trigger-2.png" /></p>
<p align="center"><i>An event that has the camera looking at a cube</i></p>
<br />
<a href="https://twitter.com/Henry00IS/status/1008840117539262464" target="_blank"><p align="center"><img src="images/brush-volumes/brush-volumes-trigger-3.png" /></p></a>
<p align="center"><i>A cinematic experience using triggers to switch cameras</i></p>

# Technical Overview

Primitive brushes must be convex. Unity's mesh collider with "Is Trigger" enabled requires meshes to be convex. This shared rule makes brushes a perfect candidate to define areas of space. The brush volumes generate a game object with a mesh collider trigger using the brush as the mesh.

Each volume type comes in two parts. The first part is an editor script that contains a custom inspector and code to add components to the built volume game objects (e.g. `Sabresaurus.SabreCSG.Volumes.TriggerVolume`, inherits from `Sabresaurus.SabreCSG.Volume`).

The second part is the component itself that will be active during play (e.g. `Sabresaurus.SabreCSG.Volumes.TriggerVolumeComponent`) which is an ordinary `MonoBehaviour` that receives `OnTriggerEnter` events by Unity because there is a mesh collider trigger.

# Programming Custom Volumes

The ability to create your own volume types is the most powerful feature. You could create your own water volumes, kill zones, loading zones or even volumes that alert nearby enemies, truly anything you want!

### Volume Type

First we have to create a script that builds the volume. These types of scripts don't exist in the final build of your game and thus require the use of "#if UNITY_EDITOR" pre-processor directives. The C# documentation will provide more details:

```csharp
#if UNITY_EDITOR

using Sabresaurus.SabreCSG;
using System;
using System.Linq;
using UnityEngine;

namespace MyGame
{
    /// <summary>
    /// This is a custom volume type that SabreCSG will recognize.
    /// </summary>
    [Serializable] // this lets unity know that we wish to save this class when the scene is saved.
    public class TestVolume : Volume
    {
        /// <summary>
        /// An incredible string that will be printed to the console.
        /// </summary>
        [SerializeField] // this lets unity know that we wish to save this variable.
        public string incredibleString = "Enter a message";

        /// <summary>
        /// Called when the inspector GUI is drawn in the editor.
        /// </summary>
        /// <param name="selectedVolumes">The selected volumes in the editor (for multi-editing).</param>
        /// <returns>True if a property changed or else false.</returns>
        public override bool OnInspectorGUI(Volume[] selectedVolumes)
        {
            var testVolumes = selectedVolumes.Cast<TestVolume>();
            bool invalidate = false;

            // we provide a text field for the user:
            string previousText = incredibleString;
            incredibleString = UnityEditor.EditorGUILayout.TextField(new GUIContent("Message", "This is the incredible string."), incredibleString);

            // if the user has input a new text:
            if (incredibleString != previousText)
            {
                // we loop over all selected volumes and apply this change.
                // this allows for multi-editing in the editor.
                foreach (TestVolume volume in testVolumes)
                    volume.incredibleString = incredibleString;

                // tell sabrecsg to update the volume brushes:
                invalidate = true;
            }

            return invalidate;
        }

        /// <summary>
        /// Called when the volume is created in the editor.
        /// </summary>
        /// <param name="volume">The generated volume game object.</param>
        public override void OnCreateVolume(GameObject volume)
        {
            // here we can customize our volume game object that will be active during play.
            // it already has a mesh collider component in place at this point.

            // let's add our component and pass on the parameters.
            TestVolumeComponent component = volume.AddComponent<TestVolumeComponent>();
            component.incredibleString = incredibleString;
        }
    }
}

#endif
```

### Volume Component

Next we have to create a script that executes our volume logic during play, the C# documentation will provide more details:

```csharp
using UnityEngine;

namespace MyGame
{
    /// <summary>
    /// This is the test volume component that is active during play.
    /// </summary>
    public class TestVolumeComponent : MonoBehaviour
    {
        /// <summary>
        /// An incredible string that will be printed to the console.
        /// </summary>
        public string incredibleString = "Enter a message";

        /// <summary>
        /// Called when a collider enters the volume.
        /// </summary>
        /// <param name="collider">The collider that entered the volume.</param>
        private void OnTriggerEnter(Collider collider)
        {
            // print our incredible string to the console.
            Debug.Log(incredibleString);
        }
    }
}
```

Don't forget, a rigid body has to fall into the trigger volume in order to have the message be printed to the console!

## Detecting Colliders

If you need to detect any collider and not just rigid bodies, add a `Rigidbody` component to your volume and set `Rigidbody.isKinematic` to `true`. This will give triggers the ability to detect colliders. It does not physically interact with the scene.
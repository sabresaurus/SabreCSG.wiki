Brushes can be turned into Volumes. A volume could be a trigger, an area with a strong wind, a body of water, a loading zone or anything else you want.

<p align="center"><img src="images/brush-volumes/brush-volumes-intro-1.gif" /></p>
<p align="center"><i>Two physics volumes pushing a cube around</i></p>

# Creating Volumes

Select a primitive brush like a "Cube Brush (2 x 2 x 2)" and in the mode of "Add" or "Subtract" set the brush to "Volume". You will see a new section in the inspector where you can select and configure the volume type, for example the "TriggerVolume". Hit play and it works out of the box! No rebuild is necessary, this workflow makes it incredibly simple to create new volumes in any shape or size.

<p align="center"><img src="images/brush-volumes/brush-volumes-1.gif" /></p>
<p align="center"><i>Turning a brush into a volume</i></p>

You can change the brush mode back to "Add" or "Subtract", you can clip volumes in half, it all works like you'd expect.

# How it works

Primitive brushes must be convex. Unity's mesh collider with "Is Trigger" enabled requires meshes to be convex. This shared rule makes brushes a perfect candidate to define areas of space. The brush volumes generate a game object with a mesh collider trigger using the brush as the mesh.

Each volume type comes in two parts, an editor script that contains a custom inspector and code to add required components to the built volume game objects (e.g. "TriggerVolume", inherits from "Volume").

The second part is the component itself that will be active during play (e.g. "TriggerVolumeComponent" or something else from your project) which is an ordinary MonoBehaviour that receives OnTriggerEnter events by Unity because there is a mesh collider trigger.
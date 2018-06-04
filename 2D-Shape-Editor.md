The 2D Shape Editor is a versatile tool to create complex 3D brushes out of 2D shapes.

Perhaps you have often wondered how to make a special design, for example, building a curved pipe, an underground channel, a baroque archway etc. There are other ways, but this is the most elegant solution: Use the 2D Shape Editor.

With the help of this tool, you can easily create a design cross-section in a two-dimensional view and then expand it to a 3D brush.

<p align="center"><img src="images/2d-shape-editor/2d-shape-editor.png" /></p>
<p align="center"><i>The 2D Shape Editor window</i></p>

<p align="center"><img src="images/2d-shape-editor/tutorial-1-13.gif" /></p>
<p align="center"><i>Showreel of brushes created with the 2D Shape Editor</i></p>

# SabreCSG Tutorials

If you wish to contribute a SabreCSG 2D Shape Editor tutorial please do so and [open a new issue](https://github.com/sabresaurus/SabreCSG/issues/new) with a link to the video or website!

**_John McGarey - SabreCSG - Intro and 2D Shape Editor Feature Set - YouTube_ - [Visit](https://www.youtube.com/watch?v=4gyiELf4-N4)**<br />

# UnrealEd Tutorials

As this tool was inspired by Unreal Editor any old tutorials you find on the web will likely work for the SabreCSG 2D Shape Editor.

**_Machismo - 2D Shape Editor Tutorial_ - [Visit](http://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/sabresaurus/SabreCSG/websites/unrealism/Unreal%20Editor%20Maximum%20%5Bunrealism.com_unrealedmax%5D%20-%202D%20EDITOR%20SHAPES.html)**<br />
**_Smeer Kat - Unreal Editor 2 Tutorial - 2D Shape Editor - YouTube_ - [Visit](https://www.youtube.com/watch?v=0s9TTUZ48pQ)**<br />
**_Smeer Kat - Unreal Editor 2 Tutorial - Advanced Doors - YouTube_ - [Visit](https://www.youtube.com/watch?v=zXRbp8N803A)**<br />
**_UnrealEd.Info - Der 2D Shape Editor_ - [Visit](http://www.unrealed.info/index.php?view=der-2d-shape-editor)** (German)<br />

# Toolbar Icons

| Icon | Description | Keyboard Shortcut
| --- | --- | --- |
| <img src="images/2d-shape-editor/ShapeEditorNew.png" /> | Create a new project. | N |
| <img src="images/2d-shape-editor/ShapeEditorOpen.png" /> | Open a project from a file. | O |
| <img src="images/2d-shape-editor/ShapeEditorSave.png" /> | Save the project to a file. | S |
| <img src="images/2d-shape-editor/ShapeEditorRotate90Left.png" /> | Rotate a selected shape or the entire project around the pivot point left by 90 degrees. | SHIFT + R |
| <img src="images/2d-shape-editor/ShapeEditorRotate90Right.png" /> | Rotate a selected shape or the entire project around the pivot point right by 90 degrees. | R |
| <img src="images/2d-shape-editor/ShapeEditorFlipVertically.png" /> | Flip the entire project vertically relative to the pivot point. | V |
| <img src="images/2d-shape-editor/ShapeEditorFlipHorizontally.png" /> | Flip the entire project horizontally relative to the pivot point. | H |
| <img src="images/2d-shape-editor/ShapeEditorZoomIn.png" /> | Zooms in the camera. | + |
| <img src="images/2d-shape-editor/ShapeEditorZoomOut.png" /> | Zooms out the camera. | - |
| <img src="images/2d-shape-editor/ShapeEditorHome.png" /> | Resets the camera position. | F |
| <img src="images/2d-shape-editor/ShapeEditorShapeDuplicate.png" /> | Duplicates the currently selected shape. | SHIFT + D |
| <img src="images/2d-shape-editor/ShapeEditorShapeCreate.png" /> | Adds another shape to the project. | A |
| <img src="images/2d-shape-editor/ShapeEditorSegmentInsert.png" /> | Splits the selected segments. | I |
| <img src="images/2d-shape-editor/ShapeEditorSegmentExtrude.png" /> | Extrudes the selected segments. | E |
| <img src="images/2d-shape-editor/ShapeEditorDelete.png" /> | Deletes the selected segments or shapes. | DEL |
| <img src="images/2d-shape-editor/ShapeEditorSegmentLinear.png" /> | Makes selected segments linear. | L |
| <img src="images/2d-shape-editor/ShapeEditorSegmentBezier.png" /> | Makes selected segments bezier curves. | B |
| <img src="images/2d-shape-editor/ShapeEditorSegmentBezierDetail.png" /> | Sets the bezier curve detail for selected segments. | D |
| <img src="images/2d-shape-editor/ShapeEditorCreatePolygon.png" /> | [Create Polygon](#create-polygon). | 1 or SHIFT + 1 |
| <img src="images/2d-shape-editor/ShapeEditorExtrudeRevolve.png" /> | [Revolve Shape](#revolve-shape). | 2 or SHIFT + 2 |
| <img src="images/2d-shape-editor/ShapeEditorExtrudeShape.png" /> | [Extrude Shape](#extrude-shape). | 3 or SHIFT + 3 |
| <img src="images/2d-shape-editor/ShapeEditorExtrudePoint.png" /> | [Extrude To Point](#extrude-to-point). | 4 or SHIFT + 4 |
| <img src="images/2d-shape-editor/ShapeEditorExtrudeBevel.png" /> | [Extrude Bevelled](#extrude-bevelled). | 5 or SHIFT + 5 |

# Creating Brushes

In order to create a 3D brush out of a 2D shape we have to add a ShapeEditorBrush to the scene. Once a ShapeEditorBrush is selected in the scene it will enable the extrude buttons in the 2D Shape Editor.

<p align="center"><img src="images/2d-shape-editor/2d-shape-arch-2.gif" /></p>
<p align="center"><i>Selecting a ShapeEditorBrush enables the extrude buttons</i></p>

# Create Polygon

| <img src="images/2d-shape-editor/tutorial-1-2.png" /> | <img src="images/2d-shape-editor/tutorial-1-8.png" /> |
| --- | --- |
| Creates a flat one sided polygon. As SabreCSG can't add or subtract this shape (it has no mass) NoCSG will be forced on the ShapeEditorBrush. | **Scale:** Allows you to scale the project. Where 0.5 is half the size and 2.0 is double the size. |

# Revolve Shape

| <img src="images/2d-shape-editor/tutorial-1-3.png" /> | <img src="images/2d-shape-editor/tutorial-1-9.png" /> |
| --- | --- |
| Revolves the shape around the pivot. Used to generate a bent pipe or to produce a curved object. Great for building curved hallways. | **Per 360:** How many steps it takes to build a full 360° curve (detail).<br />**Steps:** The amount of steps used. Half the steps of _Per 360_ yields a 180° curve.<br />**Scale:** Allows you to scale the project. Where 0.5 is half the size and 2.0 is double the size. |

# Extrude Shape

| <img src="images/2d-shape-editor/tutorial-1-4.png" /> | <img src="images/2d-shape-editor/tutorial-1-10.png" /> |
| --- | --- |
| Extrudes the shape into a 3D brush. This is the most commonly used mode. | **Depth:** How far the shape will be extruded.<br />**Scale:** Allows you to scale the project. Where 0.5 is half the size and 2.0 is double the size. |

# Extrude To Point

| <img src="images/2d-shape-editor/tutorial-1-5.png" /> | <img src="images/2d-shape-editor/tutorial-1-11.png" /> |
| --- | --- |
| Extrudes the shape towards the pivot point in the shape of a cone. | **Depth:** How far the shape will be extruded.<br />**Scale:** Allows you to scale the project. Where 0.5 is half the size and 2.0 is double the size. |

# Extrude Bevelled

| <img src="images/2d-shape-editor/tutorial-1-6.png" /> | <img src="images/2d-shape-editor/tutorial-1-12.png" /> |
| --- | --- |
| Extrudes the shape towards the pivot point in the shape of a cone. But it's then clipped at a certain distance causing a trapezoid. | **Depth:** How far the shape will be extruded.<br />**Clip Depth:** Distance of the clip.<br />**Scale:** Allows you to scale the project. Where 0.5 is half the size and 2.0 is double the size. |

# Embedded Projects

Did you forget to save your project? Luckily every time you extrude your project a copy of it gets embedded inside of the ShapeEditorBrush. You can select your ShapeEditorBrush and click the **Load Project** button to restore it anytime.

<p align="center"><img src="images/2d-shape-editor/tutorial-1-14.png" /></p>
<p align="center"><i>The ShapeEditorBrush controls.</i></p>

# Arch Example

Let's create a simple arch shape using a background image. First select the image using **Tools -> Background -> Load Image**. Then you can select a segment by clicking on the small white node and drag it around. You can split the segment by pressing **I** or clicking the <img src="images/2d-shape-editor/ShapeEditorSegmentInsert.png" /> icon. The segment that will be split is highlighted with a bold grey line.

<p align="center"><img src="images/2d-shape-editor/2d-shape-arch-1.gif" /></p>
<p align="center"><i>Splitting segments and moving them into the shape of the arch</i></p>

We can now press the Extrude Shape icon <img src="images/2d-shape-editor/ShapeEditorExtrudeShape.png" /> or press **3**.

<p align="center"><img src="images/2d-shape-editor/2d-shape-arch-3.png" /></p>
<p align="center"><i>The extrude shape popup window</i></p>

Once you press extrude the selected ShapeEditorBrush will transform into the shape you just created. You can subtract the ShapeEditorBrush from a cube and get this result:

<p align="center"><img src="images/2d-shape-editor/2d-shape-arch-4.png" /></p>
<p align="center"><i>The extruded arch ShapeEditorBrush subtracted from a cube</i></p>

# Bezier Curves

An easier method to create rounded brushes is by using bezier segments as illustrated in the animation below. You can change the detail level to determine the smoothness of the curve. Please keep in mind that having a lot of polygons may slow down CSG operations significantly.

<p align="center"><img src="images/2d-shape-editor/tutorial-1-15.gif" /></p>
<p align="center"><i>Creating an arch using a bezier segment</i></p>

# Pipes Example

Using a very simple round shape and the "Extrude Shape" and "Revolve Shape" extrusion modes you can easily create complex pipes! Try replicating the results in the image below and you will see just how easy it is!

<p align="center"><img src="images/2d-shape-editor/2d-shape-pipes.png" /></p>
<p align="center"><i>Creating pipes using simple revolved shapes</i></p>
The default tool for interacting with brushes in SabreCSG is the Resize tool. This tool allows you to quickly select, move, rotate, and scale brushes.

In Resize mode, selected brushes have a white wireframe bounding box drawn around them. Even with complex, non-cuboid brushes, the bounding box will be cuboid; this distinction is important because, when using the Resize tool, you interact with the brush by interacting with its bounding box.

<p align="center">
<img src="images/brush-tools-resize-1.png" />
</p>

# Selecting a Brush
Prior to editing a brush, it is necessary to select it. With the Resize tool, this simply means clicking on the brush. The white bounding box in Resize mode isn't used for selection, so it is necessary to click a face of the brush itself to select or deselect it. However, because the brushes are transparent, you can select a brush that is behind another brush by clicking again. By repeatedly clicking the same position, you can cycle through the possible selections, from closest to most distant. Sometimes it will be faster to reposition the camera before selecting a brush, but at other times cycling through brushes is more convenient, such as in levels with many subtractive brushes.

<p align="center">
<img src="images/brush-tools-resize-2.gif" />
<i>Cycling the selection by clicking repeatedly</i>
</p>
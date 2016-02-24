> [Wiki](Home) » [[Internal Components]] » [[Geometries]] » **textGeometry**

# textGeometry

Creates a [THREE.TextGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TextGeometry)

## Attributes
### text
``` string ``` *``` required ```*: The text that needs to be shown.

### font
``` THREE.Font ``` *``` required ```*: The font for the text.

### size
``` number ``` *``` required ```*: The size of the text.

### dynamic
``` bool ```

### name
``` string ```

### height
``` number ```: The thickness to extrude text. Default is 50.

### curveSegments
``` number ```: The number of points on the curves. Default is 12.

### bevelEnabled
``` bool ```: Turn on bevel. Default is false.

### bevelThickness
``` bool ```: How deep into text bevel goes. Default is 10.

### bevelSize
``` bool ```: How far from text outline is bevel. Default is 8.

### resourceId
``` string ```

This component can be added into [&lt;resources/&gt;](resources)! See [[Resource Types]] for more information.

===

|**[View Source](../blob/master/src/descriptors/Geometry/TextGeometryDescriptor.js)**|
 ---|

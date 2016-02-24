> [Wiki](Home) » [[Internal Components]] » [[Geometries]] » **tubeGeometry**

# tubeGeometry

Creates a [THREE.TubeGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TubeGeometry)

## Attributes
### dynamic
``` bool ```

### name
``` string ```

### path
``` THREE.Curve ``` *``` required ```*: THREE.Curve - A path that inherits from the Curve base class.

### segments
``` number ```: The number of segments that make up the tube, default is 64.

### radius
``` number ```: The radius of the tube, default is 1.

### radiusSegments
``` number ```: The number of segments that make up the cross-section, default is 8.

### closed
``` bool ```: Is the tube open or closed, default is false.

### resourceId
``` string ```

This component can be added into [&lt;resources/&gt;](resources)! See [[Resource Types]] for more information.

===

|**[View Source](../blob/master/src/descriptors/Geometry/TubeGeometryDescriptor.js)**|
 ---|

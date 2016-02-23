> [Wiki](Home) » [[Internal Components]] » [[Materials]] » **rawShaderMaterial**

# rawShaderMaterial

Creates a [THREE.RawShaderMaterial](http://threejs.org/docs/#Reference/Materials/RawShaderMaterial).

This is very similar to [ShaderMaterial](shadermaterial), except that
the vertex and fragment shader code will be exactly copied without any modifications.

## Attributes
### vertexShader
``` string ``` *``` required ```*

### fragmentShader
``` string ``` *``` required ```*

### slot
``` string ```

### transparent
``` bool ```

### alphaTest
``` number ```

### side
``` one of [THREE.FrontSide, THREE.BackSide, THREE.DoubleSide] ```

### opacity
``` number ```

### visible
``` bool ```

### wireframe
``` bool ```

### wireframeLinewidth
``` number ```

### resourceId
``` string ```

This component can be added into [&lt;resources/&gt;](resources)! See [[Resource Types]] for more information.

===

|**[View Source](../blob/master/src/descriptors/Material/RawShaderMaterialDescriptor.js)**|
 ---|

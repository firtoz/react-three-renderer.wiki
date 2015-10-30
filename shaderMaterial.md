> [Wiki](Home) ▸ [[Internal Components]] ▸ [[Materials]] ▸ **shaderMaterial**

# shaderMaterial

Creates a [THREE.ShaderMaterial](http://threejs.org/docs/#Reference/Materials/ShaderMaterial)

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

## Children:
  * [[uniforms]]: A container for uniforms. Controls the `uniforms` property for a ShaderMaterial
  * [[uniform]]: A single uniform value for a shader material

This component can be added into [&lt;resources/&gt;](resources)! See [[Resource Types]] for more information.

===

|**[View Source](../blob/master/src/descriptors/Material/ShaderMaterialDescriptor.js)**|
 ---|

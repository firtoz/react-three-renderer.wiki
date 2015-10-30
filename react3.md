> [Wiki](Home) ▸ [[Internal Components]] ▸ [[Advanced]] ▸ **react3**

# react3

See [React3](Entry-Point). Handles renderer and canvas configuration.

## Attributes
### context
``` one of [2d, 3d] ``` *``` required ```*

### canvas
``` HTMLCanvasElement ``` *``` required ```*

### onRecreateCanvas
``` function ``` *``` required ```*

### width
``` number ``` *``` required ```*

### height
``` number ``` *``` required ```*

### gammaInput
``` bool ```

### gammaOutput
``` bool ```

### sortObjects
``` bool ```

### mainCamera
``` string ```

### onAnimate
``` function ```

### clearColor
``` one of types [THREE.Color, number, string] ```

### shadowMapEnabled
``` bool ```

### shadowMapType
``` one of [THREE.BasicShadowMap, THREE.PCFShadowMap, THREE.PCFSoftShadowMap] ```

### shadowMapCullFace
``` one of [THREE.CullFaceNone, THREE.CullFaceBack, THREE.CullFaceFront, THREE.CullFaceFrontBack] ```

### shadowMapDebug
``` bool ```

### pixelRatio
``` number ```

### antialias
``` one of types [bool, number] ```

===

|**[View Source](../blob/master/src/descriptors/React3Descriptor.js)**|
 ---|

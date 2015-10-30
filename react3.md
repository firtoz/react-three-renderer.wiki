> [Wiki](Home) ▸ [[Internal Components]] ▸ [[Advanced]] ▸ **react3**

# react3

See [React3](Entry-Point). Handles renderer and canvas configuration.

Creates a [THREE.WebGLRenderer]().

## Attributes
### context
``` one of [2d, 3d] ``` *``` required ```*: The rendering context.

Currently only '3d' is supported.

### canvas
``` HTMLCanvasElement ``` *``` required ```*: The canvas to render into.

Internal usage only.

### onRecreateCanvas
``` function ``` *``` required ```*: This callback gets called every time the canvas is recreated.

This is currently internal usage only. This helps toggling of [antialias](#antialias).

### width
``` number ``` *``` required ```*: The height of the canvas and the default viewport.

### height
``` number ``` *``` required ```*: The width of the canvas and the default viewport.

### gammaInput
``` bool ```: Controls renderer gamma input.

See [THREE.WebGLRenderer#gammaInput]().

### gammaOutput
``` bool ```: Controls renderer gamma output.

See [THREE.WebGLRenderer#gammaOutput]().

### sortObjects
``` bool ```: Controls renderer object sorting.

See [THREE.WebGLRenderer#sortObjects]().

### mainCamera
``` string ```: The name of the camera to render into the canvas.

See [perspectiveCamera.name](perspectiveCamera#name).

If this value is not set, the scene can be rendered into the [&lt;viewport/&gt;](viewport) children of React3.

### onAnimate
``` function ```: This callback gets called before every frame.

### clearColor
``` one of types [THREE.Color, number, string] ```: The clear color of the renderer.

### shadowMapEnabled
``` bool ```: Toggles shadowMap usage.

> **WARNING**: Updating this value will force all materials to refresh.

### shadowMapType
``` one of [THREE.BasicShadowMap, THREE.PCFShadowMap, THREE.PCFSoftShadowMap] ```: Controls the shadowMap type.

> **WARNING**: Updating this value will force all materials to refresh.

### shadowMapCullFace
``` one of [THREE.CullFaceNone, THREE.CullFaceBack, THREE.CullFaceFront, THREE.CullFaceFrontBack] ```: Controls shadowMap face culling.

> **WARNING**: Updating this value will force all materials to refresh.

### shadowMapDebug
``` bool ```: Toggles shadowMap debugging.

> **WARNING**: Updating this value will force all materials to refresh.

### pixelRatio
``` number ```: The pixel ratio of the renderer.

Preferred value: window.devicePixelRatio.

### antialias
``` one of types [bool, number] ```: Toggles anti-aliasing of the renderer.

> **WARNING**: This recreates the whole canvas.

===

|**[View Source](../blob/master/src/descriptors/React3Descriptor.js)**|
 ---|

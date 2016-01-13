> [Wiki](Home) ▸ [[Internal Components]] ▸ [[Textures]] ▸ **texture**

# texture

Creates a [THREE.Texture](http://threejs.org/docs/#Reference/Textures/Texture)

## Attributes
### url
``` string ``` *``` required ```*

### repeat
``` THREE.Vector2 ```

### wrapS
``` one of [THREE.RepeatWrapping, THREE.ClampToEdgeWrapping, THREE.MirroredRepeatWrapping] ```

### wrapT
``` one of [THREE.RepeatWrapping, THREE.ClampToEdgeWrapping, THREE.MirroredRepeatWrapping] ```

### anisotropy
``` number ```

### crossOrigin
``` string ```: Sets the [crossOrigin property of the TextureLoader](http://threejs.org/docs/#Reference/Loaders/TextureLoader.crossOrigin).

### onLoad
``` function ```: Callback to be called when the texture was loaded.

### onProgress
``` function ```: Callback to be called while the texture is loading.

### onError
``` function ```: Callback to be called when the texture was not loaded.

### resourceId
``` string ```

This component can be added into [&lt;resources/&gt;](resources)! See [[Resource Types]] for more information.

===

|**[View Source](../blob/master/src/descriptors/Material/TextureDescriptor.js)**|
 ---|

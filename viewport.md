> [Wiki](Home) ▸ [Native Components](Native Components) ▸ viewport

### viewport

See [THREE.WebGLRenderer.setViewport](http://threejs.org/docs/#Reference/Renderers/WebGLRenderer.setViewport)

It can only be placed into the [root component](React3).

If the [mainCamera](React3#mainCamera) property of the root component is not set, then the scene will be rendered into the viewports.

## Attributes
#### x ```required```
``` number ``` The x (px) position of the viewport in the canvas
#### y ```required```
``` number ``` The y (px) position of the viewport in the canvas
#### width ```required```
``` number ``` The width (px) of the viewport in the canvas
#### height ```required```
``` number ``` The height(px) of the viewport in the canvas
#### cameraName ```required```
``` string ``` The name of the camera to render. 
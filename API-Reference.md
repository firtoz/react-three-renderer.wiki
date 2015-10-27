> [Wiki](Home) ▸ **API Reference**

See one of:

* [Core](#react-three-renderer-core) - what's exported by the module
* [Native Components](#native-components)

## [react-three-renderer (core)](Core)
* [Module entry point (ReactThreeRenderer)](ReactThreeRenderer)

## [Native Components](NativeComponents)
* Views:
  * [viewport](NativeComponents/viewport) - See [THREE.WebGLRenderer.setViewport](http://threejs.org/docs/#Reference/Renderers/WebGLRenderer.setViewport)
* Scenes
  * [scene](NativeComponents/scene) - Creates a [THREE.Scene](http://threejs.org/docs/#Reference/Scenes/Scene)
* Objects
  * [object3D](NativeComponents/object3D) - Creates a [THREE.Object3D](http://threejs.org/docs/#Reference/Core/Object3D)
  * [group](NativeComponents/group) - Creates a THREE.Group
  * Cameras
    * [orthographicCamera](NativeComponents/orthographicCamera) - Creates a [THREE.OrthographicCamera](http://threejs.org/docs/#Reference/Cameras/OrthographicCamera)
    * [perspectiveCamera](NativeComponents/perspectiveCamera) - Creates a [THREE.PerspectiveCamera](http://threejs.org/docs/#Reference/Cameras/PerspectiveCamera)
    * [cubeCamera](NativeComponents/cubeCamera) - Creates a [THREE.CubeCamera](http://threejs.org/docs/#Reference/Cameras/CubeCamera)
  * Meshes
    * [mesh](NativeComponents/mesh) - Creates a [THREE.Mesh](http://threejs.org/docs/#Reference/Objects/Mesh)
    * [line](NativeComponents/line) - Creates a [THREE.Line](http://threejs.org/docs/#Reference/Objects/Line)
    * [points](NativeComponents/points) - Creates a [THREE.Points](http://threejs.org/docs/#Reference/Objects/Points)
    * TODO:
      * Bone
      * LensFlare
      * LineSegments
      * LOD
      * MorphAnimMesh
      * SkinnedMesh
      * Skeleton
      * Sprite
  * Materials
    * [meshBasicMaterial](NativeComponents/meshBasicMaterial) - Creates a [THREE.MeshBasicMaterial](http://threejs.org/docs/#Reference/Materials/MeshBasicMaterial)
    * [meshPhongMaterial](NativeComponents/meshPhongMaterial) - Creates a [THREE.MeshPhongMaterial](http://threejs.org/docs/#Reference/Materials/MeshPhongMaterial)
    * [meshLambertMaterial](NativeComponents/meshLambertMaterial) - Creates a [THREE.MeshLambertMaterial](http://threejs.org/docs/#Reference/Materials/MeshLambertMaterial)
    * [pointsMaterial](NativeComponents/pointsMaterial) - Creates a [THREE.PointsMaterial](http://threejs.org/docs/#Reference/Materials/PointsMaterial)
    * [lineBasicMaterial](NativeComponents/lineBasicMaterial) - Creates a [THREE.LineBasicMaterial](http://threejs.org/docs/#Reference/Materials/LineBasicMaterial)
    * [lineDashedMaterial](NativeComponents/lineDashedMaterial) - Creates a [THREE.LineDashedMaterial](http://threejs.org/docs/#Reference/Materials/LineDashedMaterial)
    * [meshDepthMaterial](NativeComponents/meshDepthMaterial) - Creates a [THREE.MeshDepthMaterial](http://threejs.org/docs/#Reference/Materials/MeshDepthMaterial)
    * [meshNormalMaterial](NativeComponents/meshNormalMaterial) - Creates a [THREE.MeshNormalMaterial](http://threejs.org/docs/#Reference/Materials/MeshNormalMaterial)
    * [spriteMaterial](NativeComponents/spriteMaterial) - Creates a [THREE.SpriteMaterial](http://threejs.org/docs/#Reference/Materials/SpriteMaterial)
    * [shaderMaterial](NativeComponents/shaderMaterial) - Creates a [THREE.ShaderMaterial](http://threejs.org/docs/#Reference/Materials/ShaderMaterial)
      * [uniforms](NativeComponents/uniforms) - Creates a [THREE.Uniforms]()
      * [uniform](NativeComponents/uniform) - Creates a [THREE.Uniform]()
    * TODO:
      * LineBasicMaterial
      * LineDashedMaterial
      * Material
      * MeshFaceMaterial
      * RawShaderMaterial
      * SpriteCanvasMaterial
      * SpriteMaterial
  * Textures
    * [texture](NativeComponents/texture) - Creates a [THREE.Texture](http://threejs.org/docs/#Reference/Textures/Texture)
    * TODO:
      * CubeTexture
      * CompressedTexture
      * DataTexture
  * Geometries
    * [boxGeometry](NativeComponents/boxGeometry) - Creates a [THREE.BoxGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/BoxGeometry)
    * [sphereGeometry](NativeComponents/sphereGeometry) - Creates a [THREE.SphereGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/SphereGeometry)
    * [parametricGeometry](NativeComponents/parametricGeometry) - Creates a [THREE.ParametricGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/ParametricGeometry)
    * [planeBufferGeometry](NativeComponents/planeBufferGeometry) - Creates a [THREE.PlaneBufferGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/PlaneBufferGeometry)
    * [icosahedronGeometry](NativeComponents/icosahedronGeometry) - Creates a [THREE.IcosahedronGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/IcosahedronGeometry)
    * [octahedronGeometry](NativeComponents/octahedronGeometry) - Creates a [THREE.OctahedronGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/OctahedronGeometry)
    * [tetrahedronGeometry](NativeComponents/tetrahedronGeometry) - Creates a [THREE.TetrahedronGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TetrahedronGeometry)
    * [circleGeometry](NativeComponents/circleGeometry) - Creates a [THREE.CircleGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CircleGeometry)
    * [circleBufferGeometry](NativeComponents/circleBufferGeometry) - Creates a [THREE.CircleBufferGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CircleBufferGeometry)
    * [ringGeometry](NativeComponents/ringGeometry) - Creates a [THREE.RingGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/RingGeometry)
    * [cylinderGeometry](NativeComponents/cylinderGeometry) - Creates a [THREE.CylinderGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry)
    * [latheGeometry](NativeComponents/latheGeometry) - Creates a [THREE.LatheGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/LatheGeometry)
    * [torusGeometry](NativeComponents/torusGeometry) - Creates a [THREE.TorusGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TorusGeometry)
    * [torusKnotGeometry](NativeComponents/torusKnotGeometry) - Creates a [THREE.TorusKnotGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TorusKnotGeometry)
    * [extrudeGeometry](NativeComponents/extrudeGeometry) - Creates a [THREE.ExtrudeGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/ExtrudeGeometry)
    * TODO:
      * CubeGeometry
      * DodecahedronGeometry
      * PlaneGeometry
      * PolyhedronGeometry
      * ShapeGeometry
      * TextGeometry
      * TubeGeometry
  * Shapes
    * [shape](NativeComponents/shape) - Creates a [THREE.Shape](http://threejs.org/docs/#Reference/Extras.Core/Shape)
      * [moveTo](NativeComponents/moveTo) - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.moveTo)
      * [lineTo](NativeComponents/lineTo) - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.lineTo)
      * [bezierCurveTo](NativeComponents/bezierCurveTo) - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.bezierCurveTo)
      * [quadraticCurveTo](NativeComponents/quadraticCurveTo) - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.quadraticCurveTo)
      * [absArc](NativeComponents/absArc) - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.absArc)
      * [absEllipse](NativeComponents/absEllipse) - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.absEllipse)
      * [splineThru](NativeComponents/splineThru) - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.splineThru)
      * [hole](NativeComponents/hole) - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Shape.holes)
    * TODO:
      * Curve
      * CurvePath
      * Gyroscope
      * Path
  * Lights
    * [ambientLight](NativeComponents/ambientLight) - Creates a [THREE.AmbientLight]()
    * [directionalLight](NativeComponents/directionalLight) - Creates a [THREE.DirectionalLight]()
    * [spotLight](NativeComponents/spotLight) - Creates a [THREE.SpotLight]()
    * [pointLight](NativeComponents/pointLight) - Creates a [THREE.PointLight]()
    * TODO:
      * HemisphereLight
      * Light
  * [Resources](Resources)
    * [resources](NativeComponents/resources) - Resource Container
    * [materialResource](NativeComponents/materialResource) - reference to a material resource
    * [geometryResource](NativeComponents/geometryResource) - reference to a geometry resource
    * [shapeGeometryResource](NativeComponents/shapeGeometryResource) - reference to a geometry created from a shape resource
    * [textureResource](NativeComponents/textureResource) - reference to a texture resource
    * [shapeResource](NativeComponents/shapeResource) - reference to a shape resource
  * Helpers
    * [cameraHelper](NativeComponents/cameraHelper) - Creates a [THREE.CameraHelper](http://threejs.org/docs/#Reference/Extras.Helpers/CameraHelper)
    * [axisHelper](NativeComponents/axisHelper) - Creates a [THREE.AxisHelper](http://threejs.org/docs/#Reference/Extras.Helpers/AxisHelper)
    * [arrowHelper](NativeComponents/arrowHelper) - Creates a [THREE.ArrowHelper](http://threejs.org/docs/#Reference/Extras.Helpers/ArrowHelper)
    * TODO:
      * BoundingBoxHelper
      * BoxHelper
      * DirectionalLightHelper
      * EdgesHelper
      * FaceNormalsHelper
      * GridHelper
      * HemisphereLightHelper
      * PointLightHelper
      * SpotLightHelper
      * VertexNormalsHelper
      * WireframeHelper
* Advanced:
  * [react3](NativeComponents/react3) - Similar to a DOM document, takes care of renderer settings and other setup
  * [module](NativeComponents/module) - [Modules](Modules) - Really cool stuff
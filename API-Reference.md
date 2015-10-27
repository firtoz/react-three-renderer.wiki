> [Wiki](Home) ▸ **API Reference**

See one of:

* [Core](#react-three-renderer-core) - what's exported by the module
* [Native Components](#native-components)

## [react-three-renderer (core)](Core)
* [Module entry point (ReactThreeRenderer)](ReactThreeRenderer)

## [[Native Components]]
* Views:
  * [[viewport]] - See [THREE.WebGLRenderer.setViewport](http://threejs.org/docs/#Reference/Renderers/WebGLRenderer.setViewport)
* Scenes
  * [[scene]] - Creates a [THREE.Scene](http://threejs.org/docs/#Reference/Scenes/Scene)
* Objects
  * [[object3D]] - Creates a [THREE.Object3D](http://threejs.org/docs/#Reference/Core/Object3D)
  * [[group]] - Creates a THREE.Group
  * Cameras
    * [[orthographicCamera]] - Creates a [THREE.OrthographicCamera](http://threejs.org/docs/#Reference/Cameras/OrthographicCamera)
    * [[perspectiveCamera]] - Creates a [THREE.PerspectiveCamera](http://threejs.org/docs/#Reference/Cameras/PerspectiveCamera)
    * [[cubeCamera]] - Creates a [THREE.CubeCamera](http://threejs.org/docs/#Reference/Cameras/CubeCamera)
  * Meshes
    * [[mesh]] - Creates a [THREE.Mesh](http://threejs.org/docs/#Reference/Objects/Mesh)
    * [[line]] - Creates a [THREE.Line](http://threejs.org/docs/#Reference/Objects/Line)
    * [[points]] - Creates a [THREE.Points](http://threejs.org/docs/#Reference/Objects/Points)
    * TODO:
      * Bone
      * LensFlare
      * LineSegments
      * LOD
      * MorphAnimMesh
      * SkinnedMesh
      * Skeleton
      * Sprite
  * Lights
    * [[ambientLight]] - Creates a [THREE.AmbientLight]()
    * [[directionalLight]] - Creates a [THREE.DirectionalLight]()
    * [[spotLight]] - Creates a [THREE.SpotLight]()
    * [[pointLight]] - Creates a [THREE.PointLight]()
    * TODO:
      * HemisphereLight
      * Light
  * Helpers
    * [[cameraHelper]] - Creates a [THREE.CameraHelper](http://threejs.org/docs/#Reference/Extras.Helpers/CameraHelper)
    * [[axisHelper]] - Creates a [THREE.AxisHelper](http://threejs.org/docs/#Reference/Extras.Helpers/AxisHelper)
    * [[arrowHelper]] - Creates a [THREE.ArrowHelper](http://threejs.org/docs/#Reference/Extras.Helpers/ArrowHelper)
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
* [[Resources]]
  * [[resources]] - Resource Container
  * [[materialResource]] - reference to a material resource
  * [[geometryResource]] - reference to a geometry resource
  * [[shapeGeometryResource]] - reference to a geometry created from a shape resource
  * [[textureResource]] - reference to a texture resource
  * [[shapeResource]] - reference to a shape resource
* Materials
  * [[meshBasicMaterial]] - Creates a [THREE.MeshBasicMaterial](http://threejs.org/docs/#Reference/Materials/MeshBasicMaterial)
  * [[meshPhongMaterial]] - Creates a [THREE.MeshPhongMaterial](http://threejs.org/docs/#Reference/Materials/MeshPhongMaterial)
  * [[meshLambertMaterial]] - Creates a [THREE.MeshLambertMaterial](http://threejs.org/docs/#Reference/Materials/MeshLambertMaterial)
  * [[pointsMaterial]] - Creates a [THREE.PointsMaterial](http://threejs.org/docs/#Reference/Materials/PointsMaterial)
  * [[lineBasicMaterial]] - Creates a [THREE.LineBasicMaterial](http://threejs.org/docs/#Reference/Materials/LineBasicMaterial)
  * [[lineDashedMaterial]] - Creates a [THREE.LineDashedMaterial](http://threejs.org/docs/#Reference/Materials/LineDashedMaterial)
  * [[meshDepthMaterial]] - Creates a [THREE.MeshDepthMaterial](http://threejs.org/docs/#Reference/Materials/MeshDepthMaterial)
  * [[meshNormalMaterial]] - Creates a [THREE.MeshNormalMaterial](http://threejs.org/docs/#Reference/Materials/MeshNormalMaterial)
  * [[spriteMaterial]] - Creates a [THREE.SpriteMaterial](http://threejs.org/docs/#Reference/Materials/SpriteMaterial)
  * [[shaderMaterial]] - Creates a [THREE.ShaderMaterial](http://threejs.org/docs/#Reference/Materials/ShaderMaterial)
    * [[uniforms]] - Creates a [THREE.Uniforms]()
    * [[uniform]] - Creates a [THREE.Uniform]()
  * TODO:
    * Material
    * MeshFaceMaterial
    * RawShaderMaterial
    * SpriteCanvasMaterial
    * SpriteMaterial
* Textures
  * [[texture]] - Creates a [THREE.Texture](http://threejs.org/docs/#Reference/Textures/Texture)
  * TODO:
    * CubeTexture
    * CompressedTexture
    * DataTexture
* Geometries
  * [[boxGeometry]] - Creates a [THREE.BoxGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/BoxGeometry)
  * [[sphereGeometry]] - Creates a [THREE.SphereGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/SphereGeometry)
  * [[parametricGeometry]] - Creates a [THREE.ParametricGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/ParametricGeometry)
  * [[planeBufferGeometry]] - Creates a [THREE.PlaneBufferGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/PlaneBufferGeometry)
  * [[icosahedronGeometry]] - Creates a [THREE.IcosahedronGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/IcosahedronGeometry)
  * [[octahedronGeometry]] - Creates a [THREE.OctahedronGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/OctahedronGeometry)
  * [[tetrahedronGeometry]] - Creates a [THREE.TetrahedronGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TetrahedronGeometry)
  * [[circleGeometry]] - Creates a [THREE.CircleGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CircleGeometry)
  * [[circleBufferGeometry]] - Creates a [THREE.CircleBufferGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CircleBufferGeometry)
  * [[ringGeometry]] - Creates a [THREE.RingGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/RingGeometry)
  * [[cylinderGeometry]] - Creates a [THREE.CylinderGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry)
  * [[latheGeometry]] - Creates a [THREE.LatheGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/LatheGeometry)
  * [[torusGeometry]] - Creates a [THREE.TorusGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TorusGeometry)
  * [[torusKnotGeometry]] - Creates a [THREE.TorusKnotGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TorusKnotGeometry)
  * [[extrudeGeometry]] - Creates a [THREE.ExtrudeGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/ExtrudeGeometry)
  * TODO:
    * CubeGeometry
    * DodecahedronGeometry
    * PlaneGeometry
    * PolyhedronGeometry
    * ShapeGeometry
    * TextGeometry
    * TubeGeometry
* Shapes
  * [[shape]] - Creates a [THREE.Shape](http://threejs.org/docs/#Reference/Extras.Core/Shape)
    * [[moveTo]] - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.moveTo)
    * [[lineTo]] - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.lineTo)
    * [[bezierCurveTo]] - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.bezierCurveTo)
    * [[quadraticCurveTo]] - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.quadraticCurveTo)
    * [[absArc]] - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.absArc)
    * [[absEllipse]] - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.absEllipse)
    * [[splineThru]] - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Path.splineThru)
    * [[hole]] - see [THREE.Path#moveTo](http://threejs.org/docs/#Reference/Extras.Core/Shape.holes)
  * TODO:
    * Curve
    * CurvePath
    * Gyroscope
    * Path
* Advanced:
  * [[react3]] - Similar to a DOM document, takes care of renderer settings and other setup
  * [[module]] - [Modules](Modules) - Really cool stuff

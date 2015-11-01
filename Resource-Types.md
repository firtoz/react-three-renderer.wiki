> [Wiki](Home) ▸ [[Internal Components]] ▸ **Resource Types**

# Resource Types

Allows you to reuse entities, these help save a lot of memory

## Usage

Place [&lt;resources&gt;&lt;/resources&gt;](resources); anywhere inside [&lt;React3/&gt;](Entry-Point), or any of its children.

> The preferred place is before any other component, since it's expensive to replace, but it's up to you.

Then you can place these components inside:

* [[meshBasicMaterial]]: Creates a [THREE.MeshBasicMaterial](http://threejs.org/docs/#Reference/Materials/MeshBasicMaterial).
* [[meshPhongMaterial]]: Creates a [THREE.MeshPhongMaterial](http://threejs.org/docs/#Reference/Materials/MeshPhongMaterial).
* [[meshLambertMaterial]]: Creates a [THREE.MeshLambertMaterial](http://threejs.org/docs/#Reference/Materials/MeshLambertMaterial).
* [[pointsMaterial]]: Creates a [THREE.PointsMaterial](http://threejs.org/docs/#Reference/Materials/PointsMaterial).
* [[shaderMaterial]]: Creates a [THREE.ShaderMaterial](http://threejs.org/docs/#Reference/Materials/ShaderMaterial).
* [[lineBasicMaterial]]: Creates a [THREE.LineBasicMaterial](http://threejs.org/docs/#Reference/Materials/LineBasicMaterial).
* [[lineDashedMaterial]]: Creates a [THREE.LineDashedMaterial](http://threejs.org/docs/#Reference/Materials/LineDashedMaterial).
* [[meshDepthMaterial]]: Creates a [THREE.MeshDepthMaterial](http://threejs.org/docs/#Reference/Materials/MeshDepthMaterial).
* [[meshNormalMaterial]]: Creates a [THREE.MeshNormalMaterial](http://threejs.org/docs/#Reference/Materials/MeshNormalMaterial).
* [[spriteMaterial]]: Creates a [THREE.SpriteMaterial](http://threejs.org/docs/#Reference/Materials/SpriteMaterial).
* [[texture]]: Creates a [THREE.Texture](http://threejs.org/docs/#Reference/Textures/Texture).
* [[geometry]]: Creates a [THREE.Geometry](http://threejs.org/docs/#Reference/Extras.Geometries/Geometry).
* [[boxGeometry]]: Creates a [THREE.BoxGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/BoxGeometry).
* [[sphereGeometry]]: Creates a [THREE.SphereGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/SphereGeometry).
* [[parametricGeometry]]: Creates a [THREE.ParametricGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/ParametricGeometry).
* [[planeBufferGeometry]]: Creates a [THREE.PlaneBufferGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/PlaneBufferGeometry).
* [[icosahedronGeometry]]: Creates a [THREE.IcosahedronGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/IcosahedronGeometry).
* [[octahedronGeometry]]: Creates a [THREE.OctahedronGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/OctahedronGeometry).
* [[tetrahedronGeometry]]: Creates a [THREE.TetrahedronGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TetrahedronGeometry).
* [[circleGeometry]]: Creates a [THREE.CircleGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CircleGeometry).
* [[circleBufferGeometry]]: Creates a [THREE.CircleBufferGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CircleBufferGeometry).
* [[ringGeometry]]: Creates a [THREE.RingGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/RingGeometry).
* [[cylinderGeometry]]: Creates a [THREE.CylinderGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/CylinderGeometry).
* [[latheGeometry]]: Creates a [THREE.LatheGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/LatheGeometry).
* [[torusGeometry]]: Creates a [THREE.TorusGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TorusGeometry).
* [[torusKnotGeometry]]: Creates a [THREE.TorusKnotGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/TorusKnotGeometry).
* [[extrudeGeometry]]: Creates a [THREE.ExtrudeGeometry](http://threejs.org/docs/#Reference/Extras.Geometries/ExtrudeGeometry).
* [[shape]]: Creates a [THREE.Shape](http://threejs.org/docs/#Reference/Extras.Core/Shape).



## Components
* [[resources]]: Resource Container
* [[materialResource]]: Reference to a material resource
* [[textureResource]]: Reference to a texture resource
* [[geometryResource]]: Reference to a geometry resource.
* [[shapeResource]]: Reference to a shape resource
* [[shapeGeometryResource]]: Reference to a material created from a shape resource

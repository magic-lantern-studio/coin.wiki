> Results for the branch **X3D-v3.3** at commit `b864deab9`, from 25 December 2026. They are from one Linux computer, with all X3D build options on. How X3D is tested is described in [[X3D Version 3.3 Testing]]. This is not a certification by the Web3D Consortium.

## Summary

| What | Passed | Partial | Unsupported |
|---|---|---|---|
| Nodes of X3D 3.3 (233) | 184 | 49 | 0 |

"Passed" means that all fields can be read, written and changed, that the tests of the node pass, and that no difference from the specification is known. "Partial" means that something is missing, needs a build option, or is left to the application. The reason is given below.

- All 761 scenes of the [conformance archive](https://www.web3d.org/x3d/content/examples/ConformanceNist/index.html) were read and drawn. None of them crashed.
- 760 of the pictures were compared by eye with the small pictures of the archive. One scene has no picture.
- The bugs found by comparing the pictures are fixed. The other differences have a known reason, given below.

### Profiles

| Profile | Supported |
|---|---|
| Core, Interchange, CADInterchange, MedicalInterchange, Interactive, MPEG4Interactive | Yes |
| Immersive | With `HAVE_X3D_SCRIPTING` |
| Full | With `HAVE_X3D_SCRIPTING`, `HAVE_X3D_PHYSICS` and `HAVE_X3D_DIS`, and the limits below |

## Conformance scenes

| Group | Scenes read and drawn | Compared with a picture |
|---|---|---|
| Appearance | 181 | 181 |
| BindableNodes | 74 | 74 |
| GeometricProperties | 46 | 46 |
| Geometry | 102 | 102 |
| GroupingNodes | 58 | 58 |
| Interpolators | 30 | 30 |
| Lights | 82 | 82 |
| Miscellaneous | 23 | 22 |
| Sensors | 84 | 84 |
| Sounds | 28 | 28 |
| SpecialGroups | 25 | 25 |
| STEP | 28 | 28 |
| **All** | **761** | **760** |

### File formats

Most scenes are in the archive in several formats. The pictures are the same if at most 0.5% of the pixels are different.

| Format | Files read and drawn | Same picture as the XML file | Different |
|---|---|---|---|
| XML (`.x3d`) | 761 | | |
| Classic VRML (`.x3dv`) | 707 | 601 | 106 |
| Binary (`.x3db`) | 540 | 511 | 29 |
| VRML97 (`.wrl`), with the VRML97 nodes of Coin | 602 | 296 | 306 |

- The differences which were looked at come from the files, as the archive does not have the same contents in all formats, and for VRML97 from the older nodes of Coin.
- 55 more binary files were empty when they were downloaded, 50 of them for scenes with movies. It is not known whether they are empty in the archive.
- 14 more VRML97 files were not read. Most of them have fields which are not in VRML97, or need a file which is not there.

### Larger pictures

347 scenes also have larger pictures, seen from up to six sides. 1465 of them were compared by a program, and about 300, mainly those with the largest differences, were looked at. They were made with an older browser, from other distances, so they are only useful for the shapes. No more bugs were found.

### Files with problems

- 2 images, and 1 scene used by an `Inline` node, are not in the archive.
- 16 scenes have scripts with errors: they use `new SFString`, or functions of VRML97 such as `createVrmlFromString`, which are not in the X3D binding for ECMAScript.
- 2 scenes have scripts in files which are missing or have a different name.
- 2 scenes use a Java class. The Java binding is not implemented yet.
- `IndexedLineCoord` and `IndexedFaceCoord` have damaged numbers, and `ElevationGrid/test_zSpacing` has no `zDimension`, so nothing is drawn. The small pictures of the archive show the same.

### What was not tested

- Clicking and dragging in the scenes was not part of this run. Sensors have tests of their own.
- Movies were not played, as Coin has no decoder for them. Sounds were not listened to.

### Differences from the pictures of the archive

These have a known reason:

- Small pixel textures have smooth edges between the colors, and the pictures have sharp ones. The specification leaves the default to the browser.
- An RGB texture replaces the color of the material and of the vertices, as in the lighting tables of the specification. In a few pictures it does not.
- Highlights are calculated for each vertex, and not for each pixel.
- Lines and points are thinner, and some fonts are different.
- Moving objects are drawn at another time.
- The pictures of the STEP models are from other directions than the viewpoint in the file.

### Differences between the files of the archive

- Some binary files leave out values of `SpotLight` which were defaults in X3D 3.0. The defaults are different in 3.3, so the lights are wider.
- Some binary files have the addresses of scripts on the computer of the author, so these do not run.

### Problems found and fixed

- Viewpoints, backgrounds, fog and navigation in the file of an `Inline` node were bound when the scene was read. The specification does not allow that. They can still be bound later. The same was wrong for nodes made with `createX3DFromString()` and `createX3DFromURL()`.
- Scenes had a weak ambient light, which is not in the lighting equation of the specification. It was the default of Coin.
- `SoX3DBrowser::isProfileSupported()` did not know the names `MedicalInterchange` and `MPEG4Interactive`, and never returned `TRUE` for `Full`.
- `SoX3DBrowser::getComponentLevel()` returned a level for physics and distributed simulation in builds without them.

## Known gaps

- **Platforms:** Windows and macOS were not built or tested.
- **Files:** encrypted or signed binary files are not supported.
- **Prototypes:** an `IMPORT` statement in a prototype is ignored, with a warning.
- **Default values:** files for older versions of X3D get the default values of version 3.3.
- **Java:** the binding is planned.
- **Navigation:** Coin has no user interface of its own, so moving the viewer, and stopping at obstacles, is up to the application.
- **Network:** files from the network are only read if the application supplies them.

## Nodes

### CADGeometry

**Passed:** `IndexedQuadSet`, `QuadSet`, `CADAssembly`, `CADFace`, `CADLayer`, `CADPart`

### Core

**Passed:** `MetadataBoolean`, `MetadataDouble`, `MetadataFloat`, `MetadataInteger`, `MetadataSet`, `MetadataString`, `WorldInfo`

### CubeMapTexturing

**Passed:** `ComposedCubeMapTexture`, `ImageCubeMapTexture`, `GeneratedCubeMapTexture`

### DIS

| Partial | Reason |
|---|---|
| `EspduTransform`, `ReceiverPdu`, `SignalPdu`, `TransmitterPdu`, `DISEntityManager`, `DISEntityTypeMapping` | Needs a build with `HAVE_X3D_DIS`. Never tried with another DIS program. |

### EnvironmentalEffects

**Passed:** `Background`, `TextureBackground`, `FogCoordinate`

| Partial | Reason |
|---|---|
| `Fog`, `LocalFog` | Exponential fog is not quite dense at the end of the visibility range. |

### EnvironmentalSensor

**Passed:** `ProximitySensor`, `VisibilitySensor`, `TransformSensor`

### EventUtilities

**Passed:** `BooleanFilter`, `BooleanSequencer`, `BooleanToggle`, `BooleanTrigger`, `IntegerSequencer`, `IntegerTrigger`, `TimeTrigger`

### Followers

**Passed:** `ColorChaser`, `ColorDamper`, `CoordinateChaser`, `CoordinateDamper`, `OrientationChaser`, `OrientationDamper`, `PositionChaser`, `PositionChaser2D`, `PositionDamper`, `PositionDamper2D`, `ScalarChaser`, `ScalarDamper`, `TexCoordChaser2D`, `TexCoordDamper2D`

### Geometry2D

**Passed:** `Polyline2D`, `Polypoint2D`, `Rectangle2D`, `TriangleSet2D`, `Arc2D`, `ArcClose2D`, `Circle2D`, `Disk2D`

### Geometry3D

**Passed:** `Box`, `Cone`, `Cylinder`, `Sphere`, `IndexedFaceSet`, `ElevationGrid`, `Extrusion`

### Geospatial

**Passed:** `GeoMetadata`

| Partial | Reason |
|---|---|
| `GeoCoordinate`, `GeoLOD`, `GeoLocation`, `GeoOrigin`, `GeoPositionInterpolator`, `GeoTouchSensor`, `GeoProximitySensor`, `GeoTransform` | Heights above the geoid are used as heights above the ellipsoid, as Coin has no model of the geoid. They can be off by up to about 100 m. |
| `GeoElevationGrid` | Heights above the geoid are used as heights above the ellipsoid, as Coin has no model of the geoid. They can be off by up to about 100 m. Grids with geocentric coordinates are not drawn. |
| `GeoViewpoint` | Heights above the geoid are used as heights above the ellipsoid, as Coin has no model of the geoid. They can be off by up to about 100 m. Coin has no user interface for navigation. The values are for the viewer of the application. |

### Grouping

**Passed:** `Group`, `Transform`, `Switch`, `StaticGroup`

### H-Anim

**Passed:** `HAnimDisplacer`, `HAnimHumanoid`, `HAnimSegment`, `HAnimSite`

| Partial | Reason |
|---|---|
| `HAnimJoint` | The limits and the stiffness are only information for the application. |

### Interpolation

**Passed:** `CoordinateInterpolator`, `OrientationInterpolator`, `PositionInterpolator`, `ScalarInterpolator`, `ColorInterpolator`, `NormalInterpolator`, `CoordinateInterpolator2D`, `PositionInterpolator2D`, `EaseInEaseOut`, `SplinePositionInterpolator`, `SplinePositionInterpolator2D`, `SplineScalarInterpolator`, `SquadOrientationInterpolator`

### KeyDeviceSensor

**Passed:** `KeySensor`, `StringSensor`

### Layering

**Passed:** `Layer`, `LayerSet`, `Viewport`

### Layout

**Passed:** `Layout`, `LayoutGroup`, `LayoutLayer`, `ScreenGroup`

| Partial | Reason |
|---|---|
| `ScreenFontStyle` | Only the first name in `family` is used. |

### Lighting

**Passed:** `DirectionalLight`, `PointLight`, `SpotLight`

### NURBS

**Passed:** `CoordinateDouble`, `NurbsCurve`, `NurbsOrientationInterpolator`, `NurbsPatchSurface`, `NurbsPositionInterpolator`, `NurbsSurfaceInterpolator`, `NurbsTextureCoordinate`, `NurbsSet`, `ContourPolyline2D`, `NurbsCurve2D`, `NurbsSweptSurface`, `NurbsSwungSurface`, `Contour2D`, `NurbsTrimmedSurface`

### Navigation

**Passed:** `Viewpoint`, `Billboard`, `LOD`, `OrthoViewpoint`, `ViewpointGroup`

| Partial | Reason |
|---|---|
| `NavigationInfo` | Coin has no user interface for navigation. The values are for the viewer of the application. |
| `Collision` | Collisions are found and reported, but stopping the viewer is up to the application. |

### Networking

**Passed:** `LoadSensor`

| Partial | Reason |
|---|---|
| `Anchor` | Opening another file is up to the application. |
| `Inline` | Files from the network are up to the application. |

### ParticleSystems

**Passed:** `ConeEmitter`, `ExplosionEmitter`, `ForcePhysicsModel`, `PointEmitter`, `PolylineEmitter`, `WindPhysicsModel`, `ParticleSystem`

| Partial | Reason |
|---|---|
| `BoundedPhysicsModel` | The size of the particles is not taken into account. |
| `SurfaceEmitter` | `coordIndex` is not used. |
| `VolumeEmitter` | `internal` is not used. |

### Picking

**Passed:** `LinePickSensor`, `PickableGroup`, `PointPickSensor`, `PrimitivePickSensor`, `VolumePickSensor`

### PointingDeviceSensor

**Passed:** `CylinderSensor`, `PlaneSensor`, `SphereSensor`, `TouchSensor`

### Rendering

**Passed:** `Color`, `ColorRGBA`, `Coordinate`, `IndexedLineSet`, `LineSet`, `PointSet`, `Normal`, `IndexedTriangleFanSet`, `IndexedTriangleSet`, `IndexedTriangleStripSet`, `TriangleFanSet`, `TriangleSet`, `TriangleStripSet`, `ClipPlane`

### RigidBodyPhysics

| Partial | Reason |
|---|---|
| `CollidableOffset`, `CollidableShape`, `CollisionCollection`, `CollisionSensor`, `CollisionSpace`, `BallJoint`, `Contact`, `DoubleAxisHingeJoint`, `RigidBody`, `RigidBodyCollection`, `SingleAxisHingeJoint`, `SliderJoint` | Needs a build with `HAVE_X3D_PHYSICS`. |
| `MotorJoint`, `UniversalJoint` | Needs a build with `HAVE_X3D_PHYSICS`. The stop fields are not used. |

### Scripting

| Partial | Reason |
|---|---|
| `Script` | Needs a build with `HAVE_X3D_SCRIPTING`. ECMAScript only. The Java binding is planned. |

### Shaders

**Passed:** `ComposedShader`, `FloatVertexAttribute`, `Matrix3VertexAttribute`, `Matrix4VertexAttribute`, `ProgramShader`, `ShaderPart`, `ShaderProgram`

| Partial | Reason |
|---|---|
| `PackagedShader` | Read and written, but never used. There is no such format for OpenGL. |

### Shape

**Passed:** `Appearance`, `Material`, `Shape`, `FillProperties`, `TwoSidedMaterial`

| Partial | Reason |
|---|---|
| `LineProperties` | Line types above 5 are drawn as solid lines. |

### Sound

**Passed:** `AudioClip`, `Sound`

### Text

**Passed:** `Text`

| Partial | Reason |
|---|---|
| `FontStyle` | Only the first name in `family` is used. |

### Texturing

**Passed:** `ImageTexture`, `PixelTexture`, `TextureCoordinate`, `TextureTransform`, `MultiTextureCoordinate`, `MultiTextureTransform`, `TextureCoordinateGenerator`

| Partial | Reason |
|---|---|
| `MultiTexture` | Three modes and the source `SPECULAR` are replaced by similar ones, as the fixed OpenGL pipeline does not have them. |
| `TextureProperties` | `anisotropicDegree`, `borderColor`, `borderWidth` and `texturePriority` are not used, and `MIRRORED_REPEAT` is the same as `REPEAT`. |
| `MovieTexture` | Coin has no video decoder, so the application has to supply one. |

### Texturing3D

**Passed:** `ComposedTexture3D`, `PixelTexture3D`, `TextureCoordinate3D`, `TextureCoordinate4D`, `TextureTransform3D`, `TextureTransformMatrix3D`, `ImageTexture3D`

### Time

**Passed:** `TimeSensor`

### VolumeRendering

**Passed:** `OpacityMapVolumeStyle`, `VolumeData`, `BoundaryEnhancementVolumeStyle`, `EdgeEnhancementVolumeStyle`, `IsoSurfaceVolumeData`, `ProjectionVolumeStyle`, `SegmentedVolumeData`, `SilhouetteEnhancementVolumeStyle`, `ToneMappedVolumeStyle`, `BlendedVolumeStyle`, `CartoonVolumeStyle`, `ComposedVolumeStyle`

| Partial | Reason |
|---|---|
| `ShadedVolumeStyle` | `phaseFunction` is not used. Other shapes have no shadow on the volume. |

## Scene Access Interface

The services of ISO/IEC 19775-2, for C++ and for ECMAScript. A dash means that the service is not needed or not available in that language.

| Service | C++ | ECMAScript | Note |
|---|---|---|---|
| 6.2.2 getBrowser | Passed | Passed | `SoX3DBrowser::find()`. Scripts have `Browser` |
| 6.2.3 createBrowser | Passed | – | The constructor of `SoX3DBrowser`. Scripts are always in a browser |
| 6.3.2–6.3.5 getName, getVersion, getCurrentSpeed, getCurrentFrameRate | Passed | Passed |  |
| 6.3.6–6.3.9 profiles and components | Partial | Passed | C++ has queries for one profile or component instead of lists |
| 6.3.10 getExecutionContext | Passed | Passed |  |
| 6.3.11 createScene | Passed | Passed |  |
| 6.3.12 replaceWorld | Passed | Passed |  |
| 6.3.13 importDocument | Unsupported | Unsupported | Coin has no document object model |
| 6.3.14 loadURL | Passed | Passed | Pages that are not X3D are up to the application |
| 6.3.15 setDescription | Passed | Passed |  |
| 6.3.16 createX3DFromString | Passed | Passed |  |
| 6.3.17 createX3DFromStream | Passed | – |  |
| 6.3.18 createX3DFromURL | Passed | Passed | Local files, or what the application supplies |
| 6.3.19 updateControl | Passed | – | `beginUpdate()` and `endUpdate()` |
| 6.3.20 registerBrowserInterest | Passed | Passed |  |
| 6.3.21 getRenderingProperties | Unsupported | Partial | Scripts get the shading and antialiasing. The other values are empty |
| 6.3.22 getBrowserProperties | Unsupported | Unsupported |  |
| 6.3.23 changeViewpoint | Passed | Passed |  |
| 6.3.24 print/println | Passed | Passed |  |
| 6.3.25 dispose | Passed | – | The destructor |
| 6.3.26 setBrowserOption | Unsupported | Unsupported |  |
| 6.4.1–6.4.6 version, encoding, profile, components, units, URL | Passed | Passed |  |
| 6.4.7–6.4.10 nodes and their names | Passed | Passed |  |
| 6.4.11–6.4.14 prototypes and external prototypes | Passed | Passed |  |
| 6.4.15 getRootNodes | Passed | Passed |  |
| 6.4.16, 6.4.17 routes | Passed | Passed |  |
| 6.5.2, 6.5.3 metadata | Passed | Passed |  |
| 6.5.4, 6.5.5 exported nodes and root nodes | Passed | Passed |  |
| 6.6.2–6.6.5 node type and fields | Passed | Passed |  |
| 6.7.2–6.7.6 field access, type, name and value | Passed | Passed |  |
| 6.7.7 registerFieldInterest | Passed | Passed | C++ uses `SoFieldSensor` |
| 6.8 route services | Passed | Passed |  |
| 6.9 prototype services | Passed | Passed |  |
| 6.10 configuration services | Passed | Passed |  |
| 6.12 matrix services | Passed | Passed | C++ uses `SbMatrix` and `SbDPMatrix` |

This page describes how X3D support in Coin is tested, and the results for **Phase 8, part 1 (conformance run)**, commit `b864deab9` on branch `X3D-v3.3`. Results are from 25 December 2026, unless a section says otherwise.

All 233 nodes of X3D 3.3 can be used: those of the Immersive, CADInterchange and MedInterchange profiles, including GLSL shaders and volume rendering, and the other 101 nodes of the Full profile, including cube maps, followers, pick sensors, layers, layouts, geospatial nodes, NURBS, humanoid animation, particles, rigid body physics and distributed simulation. Files can be read and written in the XML (`.x3d`), Classic VRML (`.x3dv`) and compressed binary (`.x3db`) encodings, and Inventor and VRML97 scenes can be converted to X3D.

> **Correction:** earlier versions of this page said that about two million damaged files were read in Phases 2 and 3 without a crash. Those results are withdrawn. The files were read from memory, where Coin did not recognize X3D because of a bug, so the X3D readers were not tested. The bug is fixed, and the test was repeated in Phases 4 to 7. See [Damaged files](#damaged-files). Earlier versions also counted two tests as passed which are skipped on the test computer, with and without the X3D work.

## Results at a glance

- All X3D tests pass: 122, or 131 with scripting, physics and distributed simulation. With VRML97 off, the one which converts VRML97 scenes is skipped.
- All 761 scenes of the Web3D conformance archive were read and drawn without a crash. 760 were compared with the pictures of the archive. See [Conformance scenes](#conformance-scenes), and [[X3D Version 3.3 Conformance]] for the result of each node and the known gaps.
- In Phase 7, 601 conformance scenes were written and read back in all three encodings. 1,788 of the 1,803 results are the same as the original.
- All 500 binary files from the conformance archive, which were made by another X3D tool, were read correctly.
- 23 CAD scenes were drawn and looked at, and shaders were tried with 15 scenes made for another browser.
- Volumes were compared with 12 of the 13 reference images of the specification. Most show the same structure, but brightness and density often differ. See [Volumes](#volumes).
- 236,655 damaged X3D files were read in Phase 7, and about 121,000 X3D files and 867,000 volume files in Phase 6, without a crash, memory error or leak in X3D.
- None of Coin's existing tests newly fail in any combination of the VRML97 and X3D options. See [Test suite](#test-suite).
- With X3D off, the library exports exactly the same symbols as `master`.
- Only Linux has been tested. See [Not covered yet](#not-covered-yet).

## Running the tests

Run these commands from the top of the source tree:

```sh
cmake -S . -B build-x3d -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCOIN_BUILD_TESTS=ON -DCOIN_STRICT_WARNINGS=ON -DHAVE_X3D=ON
cmake --build build-x3d
```

| To run | Command |
|---|---|
| All tests | `ctest --test-dir build-x3d -j4 --output-on-failure` |
| Only the X3D tests | `ctest --test-dir build-x3d -R '^X3D_' --output-on-failure` |
| One X3D test directly | `build-x3d/bin/CoinX3DTest group` |

Add `-DHAVE_VRML97=OFF` to test X3D without VRML97. `HAVE_X3D` is off by default.

To also run ECMAScript, and the test `X3D_ecmascript`, first [install QuickJS-ng](https://github.com/magic-lantern-studio/coin/wiki/Extensible-3D-(X3D)#scripting-with-quickjs-ng), and then add `-DHAVE_X3D_SCRIPTING=ON`.

To also simulate rigid bodies, first [install ODE](https://github.com/magic-lantern-studio/coin/wiki/Extensible-3D-(X3D)#rigid-body-physics-with-ode), and then add `-DHAVE_X3D_PHYSICS=ON`. This adds five tests and leaves out `X3D_nophysics`.

To also send and receive messages of distributed simulations, add `-DHAVE_X3D_DIS=ON`. No other library is needed. This adds five tests and leaves out `X3D_nodis`. The tests open UDP ports on `127.0.0.1` and use one multicast group. They are not built on Windows.

The tests which draw need an OpenGL context. Without one, they are reported as skipped, except `X3D_scene`, which only leaves out its drawing checks. On a computer with no display, run `ctest` under `xvfb-run`.

This can also help on a computer with a display. On the test computer, a few pictures in thousands had colours of the desktop in them, in old and new tests, and the test then failed. This did not happen in 60 runs of one test under Xvfb.

### With memory checks

Release builds leave out Coin's internal assertions, so also run the X3D tests in a debug build with the address and undefined-behaviour sanitizers (GCC or Clang):

```sh
cmake -S . -B build-x3d-san -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DCOIN_BUILD_TESTS=ON -DHAVE_X3D=ON \
  -DCOIN_THREADSAFE=ON -DCOIN_ENABLE_SANITIZERS=ON
cmake --build build-x3d-san --target CoinX3DTest
ctest --test-dir build-x3d-san -R '^X3D_' --output-on-failure
```

With GCC 13, 14 of the 131 tests are reported as failed in this build because of a cast, although their checks pass. They are tests with pointing devices, viewpoint lists or layers. In package 7d there were 48, as every scene which was drawn reached this cast. The sanitizer reports the cast from `SoPath` to `SoFullPath` in `X3DPointer.cpp`, `X3DBrowser.cpp`, `X3DScene.cpp` and the test program, which is the usual way to get a full path in Open Inventor. Its message printer then leaks a few bytes, which is what makes the tests fail.

`X3D_text`, `X3D_screentext`, `X3D_convert`, `X3D_convertvrml`, `X3D_ecmascript`, `X3D_physicserrors` and `X3D_disnodes` are also reported as failed on the test computer, because of memory which was allocated when Coin looked for a font with Fontconfig.

To run the tests without leak detection, put `ASAN_OPTIONS=detect_leaks=0` before the last command.

## What the X3D tests check

The source is in `testsuite/x3d`.

| Test | Checks |
|---|---|
| `X3D_typeinfo` | The type table has all 233 nodes. Name lookup, abstract types, component, level and value ranges, and two corrections made from the ISO text |
| `X3D_nodes` | Every X3D node class has exactly the fields in the type table, with the right type, access type and default value. Caching fields inherited from `SoSeparator` are allowed. New node classes are included automatically |
| `X3D_fields` | The seven new field classes can be read, written, compared and copied |
| `X3D_group` | Adding and removing children by method and by event, `NULL` children, copying, state isolation, and paths that stay correct when children change |
| `X3D_io` | A scene written in Inventor ASCII and binary format reads back correctly, including a shared node |
| `X3D_box` | Bounding box, picking, primitive count, generated triangles and search |
| `X3D_material` | Colours, shininess and transparency reach the traversal state |
| `X3D_interpolator` | Values between, at and outside the keys, when events are sent, routes and copying |
| `X3D_render` | An animated box is drawn in the right place, `solid` works, and the image is identical to Coin's `SoCube` |
| `X3D_shapes`, `X3D_shapenode`, `X3D_rendershapes` | Sphere, cone and cylinder, and shapes with and without an appearance or material |
| `X3D_transform` | The transformation, bounding box and matrix |
| `X3D_properties` | Coordinates, normals, colours and texture coordinates |
| `X3D_interpolators` | The other interpolators, including colours in HSV space |
| `X3D_faceset`, `X3D_trianglesets`, `X3D_lines` | Triangles, normals, colours and indices of the face, triangle, line and point sets, including indices out of range |
| `X3D_textures`, `X3D_texcoords`, `X3D_rendertextures` | Image, pixel and multiple textures, texture transforms and generated coordinates |
| `X3D_lights` | Which shapes a light is for, and its colour and ambient intensity |
| `X3D_bindable`, `X3D_background` | Binding a node, the camera for a viewpoint, and the sky, ground and images of a background |
| `X3D_time` | Start, stop, loop, pause, restart and fields which can not change while active |
| `X3D_readfields` | Every field of all 233 nodes is read from both encodings |
| `X3D_readscene` | One scene in both encodings gives the same nodes, shared nodes, routes and header information |
| `X3D_readerrors` | Messages for errors and for what is not supported, and the limits on size, depth, repeated use and prototypes |
| `X3D_readfiles` | Reading through `SoDB`, from an Inventor `File` node, and images next to a scene |
| `X3D_scene` | Binding stacks, the camera which follows the viewpoint, global lights and the bound background |
| `X3D_events` | The order and time of events, routes in a loop, and the Boolean, integer and time utilities |
| `X3D_switch`, `X3D_elevationgrid`, `X3D_pointlights` | The chosen child, the surface of a grid, and point and spot lights |
| `X3D_touch`, `X3D_drag`, `X3D_anchor` | Touch, plane, sphere and cylinder sensors, and following a link, with simulated mouse events |
| `X3D_keys` | Key and string sensors, with simulated key events |
| `X3D_environmental` | Proximity and visibility sensors when the viewer moves |
| `X3D_prototypes` | The same prototypes in both encodings: default values, nodes as values, nested prototypes, routes to and from instances, and copying |
| `X3D_externalfiles` | Prototypes in other files, `Inline`, `IMPORT` and `EXPORT`, files which are loaded later or removed, and files inside themselves |
| `X3D_extrusion`, `X3D_geometry2d` | The surface, caps and normals of an extrusion, and the 2D shapes |
| `X3D_text` | Text in all directions and alignments |
| `X3D_lod`, `X3D_billboard`, `X3D_collision` | The chosen level, turning towards the viewer, and events when the viewer moves into something |
| `X3D_fog`, `X3D_lineproperties` | The bound fog, and the types and width of lines |
| `X3D_loadsensor` | Progress and time limits when files are loaded |
| `X3D_audio` | Reading sound files, start, stop and pitch, and loudness and direction at different places. No sound device is needed |
| `X3D_movie` | Frames from a decoder made for the test, forwards and backwards |
| `X3D_script` | The order of calls to a script, its fields, other nodes, prototypes, copies, and scripts which remove themselves. Uses a script engine made for the test |
| `X3D_browser` | The C++ SAI: loading, creating and replacing scenes, changing several fields at the same time, and what is supported |
| `X3D_writescene` | Scenes written in each encoding and read back: nodes, names, routes, prototypes, scripts, imports and exports, and what can not be written |
| `X3D_binary` | Binary files, the different forms other tools write, and errors for damaged and encrypted files |
| `X3D_quadsets` | Triangles, normals and colours of quad sets, including concave quads and wrong indices |
| `X3D_cad` | CAD assemblies, parts, faces and layers: drawing, picking, hidden layers, reading and writing |
| `X3D_shaders` | Which shader is used, compiling again, errors, unsupported languages, source code in files and data URLs, and what other shapes look like |
| `X3D_shaderfields` | Values of 26 types of fields in a shader, textures, wrong types, routes, prototypes, and reading and writing |
| `X3D_vertexattributes` | Numbers and matrices for each vertex, in face sets, quad sets, lines and elevation grids |
| `X3D_texture3d` | 3D textures, their coordinates and transforms, and 3D textures in shaders |
| `X3D_volumefiles` | DDS, DICOM, NRRD and .vol files, and errors for damaged files |
| `X3D_clipplanes` | What a clip plane cuts away, in its group or the whole scene, and picking |
| `X3D_fillproperties` | Filled and hatched shapes |
| `X3D_orthoviewpoint`, `X3D_viewpointgroups` | Parallel projection, and which viewpoints are used when stepping through them |
| `X3D_curves2d` | The other 2D shapes, such as arcs and circles |
| `X3D_volumes` | Colours of small volumes: number of components, orientation, shapes inside, clip planes, fog, transparency types, two OpenGL contexts and picking |
| `X3D_volumestyles` | Colours for each volume style, calculated by hand from the tables of the specification |
| `X3D_volumesegments` | Segments with their own styles, and iso surfaces |
| `X3D_splines` | The spline, 2D and rotation interpolators and `EaseInEaseOut`, with values calculated by hand |
| `X3D_localfog` | Which shapes a local fog is for, its scale and type, and fog coordinates for surfaces and lines |
| `X3D_twosidedmaterial` | Colours of the front and back, with light, transparency and solid shapes |
| `X3D_texturebackground` | The six sides, several textures, transparency and changed images |
| `X3D_transformsensor` | Events when an object enters, moves in, leaves or is removed from the box |
| `X3D_cubemap` | The corners of all six sides from textures and DDS files, coordinates, errors, and cube maps in shaders |
| `X3D_generatedcubemap` | What is in the generated images, when they are updated, and that sensors and the rest of the picture are not affected |
| `X3D_chasers`, `X3D_dampers` | Values during a transition, calculated by hand, several transitions at the same time, `set_value`, `isActive`, and arrays of another length |
| `X3D_linepick`, `X3D_linepicksurfaces` | Points, normals and texture coordinates where lines meet shapes, in each sort order, and lines on or inside of a surface |
| `X3D_pointpick` | Points in closed, open and concave shapes, and in line with edges and corners |
| `X3D_primitivepick`, `X3D_volumepick` | Shapes which touch a box, cone, cylinder, sphere or convex hull, and their order |
| `X3D_pickablegroup` | Which shapes can be found for each `objectType` and `matchCriterion`, with nested groups |
| `X3D_picktargets` | Targets with transformations and several instances, in files and prototypes, warnings, changes to the scene, and a sensor which controls a follower |
| `X3D_layers` | The order of layers, own viewpoints, backgrounds, headlights, lights and clip planes, transparent objects, cube maps, a change of the active layer, the bounding box, paths, prototypes, reading, writing and copying |
| `X3D_layerevents` | Picking, pointing device sensors, `ProximitySensor` and pick sensors in several layers, `isPickable`, and the viewpoints a browser uses |
| `X3D_viewport` | The exact edges of viewports as groups and in layers, inside each other, and picking in them |
| `X3D_layout` | The exact region and scale for each unit, alignment and scale mode of a layout, and groups in groups |
| `X3D_screengroup`, `X3D_screentext` | The size in pixels at different distances and scales, the same pixels for text in each place, justification, picking, and bounding boxes |
| `X3D_geosystem` | Geodetic, UTM and geocentric coordinates compared with calculated values, order options, `GeoOrigin`, warnings, and values which are not finite |
| `X3D_geolocation` | The same picture at seven places as without geographic coordinates, with and without `GeoOrigin` and inside other groups, objects of a millimetre, bounding boxes, and `GeoTransform` |
| `X3D_geoorigin` | The moving local origin, changes of the viewpoint, navigation speed, the size of the earth, clip planes, backgrounds, layers, and the camera of an application |
| `X3D_geogeometry` | `GeoCoordinate` in several shapes, picking, `GeoTouchSensor`, and heights, sides, textures and the curve of a `GeoElevationGrid` |
| `X3D_geosensors` | `GeoPositionInterpolator`, `GeoProximitySensor`, and the other sensors near a geographic place |
| `X3D_geolod` | Loading and removing files, missing and late files, a file which uses itself, `GeoMetadata`, and units |
| `X3D_nurbscurve` | An exact circle, curves compared with the definition, tessellation, closed curves, and knots, weights and orders which are not valid |
| `X3D_nurbssurface` | An exact sphere, surfaces with weights and edges compared with the definition, normals, closed surfaces, the visible side, limits, and geographic control points |
| `X3D_nurbstexcoords` | Each kind of texture coordinates, and an image on a surface |
| `X3D_nurbstrimming` | Area and border of surfaces with holes, islands and several parts, contours which are open or not allowed, and events |
| `X3D_nurbssweeps` | Swept and swung tori, cylinders and a hemisphere, their front, and the same points as an `Extrusion` |
| `X3D_nurbsset` | No gaps between surfaces with a common border, changes, and `tessellationScale` |
| `X3D_nurbsinterpolators` | Places, directions and normals along curves and surfaces |
| `X3D_hanimskeleton` | Joints, segments, sites and viewpoints of a humanoid, their transforms, and changes |
| `X3D_hanimskin` | Points and normals of a skin which follow the joints, and shapes which use the same coordinates |
| `X3D_hanimdisplacers` | Displacers of segments and joints |
| `X3D_particleemitters` | Where each emitter creates particles, their direction, speed and number |
| `X3D_particlephysics` | Forces, wind, and surfaces which particles hit |
| `X3D_particledrawing` | Each type of geometry, colours and texture coordinates by age, transparency, bounding boxes and picking |
| `X3D_particleevents` | Starting, stopping, `createParticles` and `isActive` |
| `X3D_collidables` | Shapes and offsets for collisions are drawn, picked and written, with and without physics |
| `X3D_rigidbodies` | Only with physics: gravity, forces, damping, resting and fixed bodies, routes and copies |
| `X3D_contacts` | Only with physics: bounces, friction, stacked boxes, offsets, and contacts from the application |
| `X3D_collisionsensor` | Only with physics: `contacts`, `intersections` and `isActive`, and contacts which are sent to the bodies |
| `X3D_joints` | Only with physics: each kind of joint, limits, motors and outputs |
| `X3D_physicserrors` | Only with physics: extreme and wrong values, nodes which are removed during the simulation, and node lists which get shorter |
| `X3D_nophysics` | Only without physics: bodies do not move, and there is one warning |
| `X3D_disnodes` | Matrix, events and articulated parts of an entity, and the symbols and texts of radios, all without the network |
| `X3D_diswriter` | Only with distributed simulation: the bytes of the messages for entities and events, with and without geographic coordinates |
| `X3D_disreader` | Only with distributed simulation: received states and events, timeouts, RTP headers, and movement between messages with each algorithm |
| `X3D_disradio` | Only with distributed simulation: the bytes and values of the radio messages |
| `X3D_disnetwork` | Only with distributed simulation: which addresses are allowed, used ports, multicast, and damaged messages |
| `X3D_dismanager` | Only with distributed simulation: new and removed entities, their models, and 2,000 entities |
| `X3D_nodis` | Only without distributed simulation: there is one warning |
| `X3D_ambient` | Scenes have no ambient light of their own, light set by the application is kept, and shapes after the scene are not changed |
| `X3D_services` | Browser and scene services which the other tests do not use, such as supported profiles and components, imported nodes, external prototypes and `META` statements |
| `X3D_inlinebinding` | Which viewpoint, background, fog and navigation node is bound first, with `Inline` files, prototypes, and nodes made from a string or a file |
| `X3D_convert` | Inventor scenes converted to X3D: shapes, materials, textures, lights, cameras, engines, and warnings for what is left out |
| `X3D_convertvrml` | VRML97 scenes converted to X3D. Skipped with VRML97 off |
| `X3D_ecmascript` | Only with scripting: the ECMAScript types and functions, errors in scripts, and the limits for endless loops, recursion and memory |
| `X3D_NoSymbolsWhenDisabled` | Only in Linux builds with X3D off: the shared library exports no X3D symbols |

## Results

The test suite, the conformance scenes and the exported symbols are for Phase 8, part 1. The other results are from Phase 7 or before, and were not repeated.

### Test suite

| VRML97 | X3D | Scripting, physics and distributed simulation | Tests | Passed | Skipped | Failed on `master` too | New failures |
|---|---|---|---|---|---|---|---|
| On | Off | Off | 1,165 | 1,144 | 2 | 19 | 0 |
| Off | Off | Off | 1,135 | 1,114 | 2 | 19 | 0 |
| On | On | Off | 1,286 | 1,265 | 2 | 19 | 0 |
| Off | On | Off | 1,256 | 1,234 | 3 | 19 | 0 |
| On | On | On | 1,295 | 1,274 | 2 | 19 | 0 |

ODE was not installed in a system directory for these tests, so `LD_LIBRARY_PATH` had the directory of its libraries. Without that, `SoCallbackListAddAtomic` and `SoCallbackListCopyAtomic` also fail, as they build a program of their own and the linker does not find libccd, which ODE needs.

These runs used the Intel graphics driver. All X3D tests were also run under Xvfb with Mesa's software renderer, llvmpipe, and pass.

For comparison, `master` at `4aed145f7` passes 1,143 of 1,164 tests with VRML97 on, and 1,113 of 1,134 with it off, and skips 2, with the same driver. `AlphaTestGLX_float` fails there, but passes with the software renderer. `SceneTexture2BackgroundPbuffer` is skipped everywhere on the test computer, and `TextureSizeLimit_cap-keeps-proxy-2d` only with the Intel driver. `CcListDiagnosticContracts` has a time limit, and sometimes passes.

All five combinations compile without warnings from the X3D sources, and with `COIN_STRICT_WARNINGS=ON`. The checks of all 131 X3D tests also pass in the sanitizer build. The only reports are those described under [With memory checks](#with-memory-checks).

`X3D_clipplanes` fails now and then when many tests run at the same time, about once in 100 runs, and passes when it is repeated. This was seen in package 7f. The cause is not known.

### Distributed simulation

The tests compare every kind of message with byte positions which were written by hand. The order of the fields was taken from the source code of [open-dis-cpp](https://github.com/open-dis/open-dis-cpp) and Wireshark. Neither program was run, and Coin has not exchanged messages with another DIS program.

The messages go through real UDP sockets on the test computer. 20,000 damaged messages, and shortened ones of every length, were received without a crash or memory error.

All 21 [example scenes](https://www.web3d.org/x3d/content/examples/Basic/DistributedInteractiveSimulation/index.html) of the archive can be read, and were drawn. Written and read back in all three encodings, 59 of 63 results are the same. Three of the others are from a scene for X3D 4.0, and one leaves out values which are the same as the default. Most examples use multicast addresses, so there is a warning unless the application allows them. Some have errors in their scripts, or need Java.

Times on the test computer, for entities which move by dead reckoning:

| Nodes, half of them senders | Time for one frame |
|---|---|
| 1,000 | 1.4 ms |
| 4,000 | 10 ms |
| 16,000 | 89 ms |

An early run took much longer with many entities, because of the code for events from an earlier phase. This was fixed before these times were measured.

Some things differ from the specification, or are an interpretation:

- By default, scenes can only exchange messages with programs on the same computer, as they can be from someone who is not trusted. An application can allow others with `SoX3DDB::setNetworkCallback()`.
- If `geoCoords` is 0 0 0, a place (x, y, z) is (x, −z, y) in messages. Otherwise, messages have geocentric coordinates, as other simulations expect.
- An entity is not active any more after 12 seconds without a message.
- Messages do not tell which weapon was fired, so receivers always get `fired1`.
- `DISEntityManager` does not use `siteID` and `applicationID`. It leaves out entities which already have a node in the program.
- Two events in the same frame are sent or received in different frames, as they use the same fields.
- The parameters of the antenna and the modulation are sent as zeros, as there are no fields for them.
- The exercise number is always 1 in messages which are sent, and is not checked in others, as there is no field for it.

### Rigid body physics

This was tested for package 7g.

34 example scenes were drawn at four times and looked at. They move plausibly, but some do not run as intended:

- Several have bodies which are not in a `CollisionCollection`, or have no such node. These do not collide, so they fall through the floor.
- One needs a prototype file which was not available, and one needs device sensors and Java classes of another browser.
- Some images were not available.

Times on the test computer, for bodies which touch each other:

| Scene | Time for one update |
|---|---|
| 100 boxes | 2.1 ms |
| 500 boxes | 8.7 ms |
| 500 balls | 5.7 ms |
| 100 boxes made of triangles | 5.0 ms |

Some things differ from the specification, or are an interpretation:

- The simulation has steps of 1/120 second, and at most 0.25 seconds for each frame.
- Bounces are approximate. A ball with a bounce of 1 loses about 5% of its energy each time. In one test, a ball had a speed of 1.447 instead of 1.5 after a bounce, and the test allows this.
- After a collision, bodies which overlap are only moved apart slowly, unless `maxCorrectionSpeed` is set. Otherwise they would jump.
- The place of a body replaces the translation and rotation of its `CollidableOffset`.
- The anchor points which joints send are in world coordinates.
- The stop fields of `MotorJoint` and `UniversalJoint` are not used, as these nodes have no limits.
- If ODE can not calculate something, there is a warning, and the bodies stay where they are.

The tests found two problems from before this package, which are fixed. Assigning a shorter list to an `SoMFNode` field, as a route does, kept references to the removed nodes, which could crash later. This is a problem in Coin which is also on `master`, and the fix is only compiled with X3D on. Also, a script with nodes in a field got an extra event when only a field of such a node changed.

### Humanoid animation

This was tested for package 7f.

21 example figures were drawn and looked at, six of them at several times, and look as expected.

| Example | Time for one update | Time to draw |
|---|---|---|
| `JinLOA4Animated`, with 292 joints | 10 ms | 4 ms |
| `JoeKickAnimation` | 1 ms | 1 ms |

The first of these took about 110 ms for an update before a problem in an earlier phase was fixed. A grouping node checked all of its children again whenever something in one of them changed.

Some things are an interpretation, or are left to the application:

- The fields of the skin's coordinates and normals do not change. All shapes which use the same nodes get the new values.
- The limits and stiffness of joints, and the mass of segments, are only information.
- The nodes in `joints`, `segments` and `sites` are not drawn because of these fields.

### Particles

This was tested for package 7f.

18 example scenes were drawn and looked at, and look as expected. The fire of one is white, because its image was not available.

Times on the test computer, at 400 × 400 pixels:

| Particles | Time for one update | Time to draw |
|---|---|---|
| 10,000 quads | 0.2 ms | 2.7 ms |
| 10,000 sprites, with a force and wind | 0.2 ms | 1.0 ms |
| 10,000 points which can hit a sphere | 3.9 ms | 1.1 ms |
| 1,000 boxes | less than 0.1 ms | 2.7 ms |

Some things differ from the specification, or are an interpretation:

- A system has at most 100,000 particles.
- `geometryType` decides what is drawn. One sentence of the specification says that `geometry` has preference.
- Particles keep their energy when they hit a surface, and their size is ignored.
- There is no effect of forces if the mass is 0.
- `coordIndex` of `SurfaceEmitter` and `internal` of `VolumeEmitter` are not used. A `VolumeEmitter` whose surface is not closed creates no particles.
- Lines, points and sprites can not be picked, as in the specification.

### NURBS

This was tested for package 7e.

The tests compare curves and surfaces with the definition of the basis functions, and with exact circles, spheres and tori.

21 of the NURBS examples in the Web3D archive were drawn and looked at, and look as expected. For seven of them, only the `.x3d` file can be read, as the `.x3dv` file has a `trimmingContour` field inside of its own list. Those seven `.x3d` files were also written in the three encodings and read back, without a difference.

Times for new triangles after a change of the control points:

| Example | Surfaces | Triangles | Time |
|---|---|---|---|
| `AnimatedNurbsPatchSurfaceHead` | 1 | 22,680 | 5 ms |
| `MobiusNurbs` | 3 | 22,680 | 6 ms |
| `HurricaneLantern` | 9 | 119,862 | 27 ms |
| `FredTheBunny` | 20 | 158,560 | 36 ms |
| `StampX3dLetters`, trimmed | 76 | 30,244 | 35 ms |

Some things differ from the specification, or are an interpretation:

- A knot can be repeated as often as the order at the ends, as in most files. The specification allows one less.
- The front of a `NurbsSweptSurface` with a closed cross section is its outside. The direction of the path does not matter, although the specification says it does.
- The outermost trimming contour must be counterclockwise. If it is clockwise, it is a hole in the whole surface.
- The profile of a `NurbsSwungSurface` keeps its size along the path.

The tests found a problem in an earlier phase, which is fixed. If a node had been sent to `addChildren` or `removeChildren`, a later change of that node repeated the event, so it could be added or removed again.

### Geospatial nodes

This was tested for package 7d.

Conversions were compared with values from a separate calculation for five places, on three ellipsoids. They agree to within 0.02 mm.

12 of the geospatial examples in the Web3D archive were drawn and looked at. Eight show what they should, apart from images and other files which could not be found for some of them. The other four show nothing: two need files which could not be loaded, one is a template, and one is a part of another scene without a viewpoint of its own.

A scene with 2,000 boxes took about 21 ms per frame with a `GeoLocation` for each one, and about 6 ms with a `Transform` for each one, at 400 x 400 pixels with the Intel driver.

Some things differ from the specification, or are an interpretation:

- There is no geoid model. Heights over the WGS84 geoid are used as heights over the ellipsoid, with a warning. They can be off by up to about 100 m.
- `GeoOrigin` is not allowed in X3D 3.3, but many files in the archive have it. It is used, with a warning.
- `UNIT` statements are not used for geographic coordinates, with a warning.

The tests found two problems in earlier phases, which are fixed. A `Background` inside a `Transform` which moves it could be missing, and a `ClipPlane` beside a parent of the background used the rotation of that parent.

### Layers and layouts

This was tested for package 7c.

The parts of the Web3D archive which were searched (basic and advanced examples, the NIST conformance scenes and the Savage models) have no scenes for these nodes. So the tests follow the text of ISO/IEC 19775-1, clauses 35 and 36, and compare the edges and colours in small pictures with what it says. Two things are an interpretation:

- The view of a layer is fitted into its viewport. A `Viewport` used as a group only hides what is outside of it.
- In an `Inline` file, `LayerSet` is ignored with a warning, as only one is allowed in a scene.

An example with the same objects from the front, side, top and an oblique direction, and a line of text over them, was drawn and looked at. It has five layers, and took about 2.6 ms for a frame of 600 x 400 pixels with the Intel driver. Drawing speed was not compared with the previous package.

The tests found a problem in an earlier phase, which is fixed: `SoX3DScene::getCamera()` could destroy a scene which had no reference yet.

### Followers

This was tested for package 7b.

`PositionChaser` and `OrientationChaser` were compared with the script versions in the Web3D archive, with destinations which change several times during a transition. The scripts keep destinations only for fixed steps, so they are approximations. The results get closer as the steps get finer:

| Steps in one transition | Updates per second | Largest difference in position | Largest difference in rotation |
|---|---|---|---|
| 10 | 60 | 0.32 | 0.042 |
| 50 | 300 | 0.13 | 0.017 |
| 100 | 600 | 0.10 | 0.013 |

Positions were up to 9.5 from the origin, and rotations are in radians. The dampers were not compared this way. Their tests use values calculated by hand.

All 17 [follower scenes](https://www.web3d.org/x3d/content/examples/Basic/Followers/index.html) of the archive load and run. Five give warnings: two call the function `multVec`, which X3D does not have but Coin accepts since package 7g, and three use a prototype which was not found. The scenes were not drawn. The archive index of basic examples has no scenes for pick sensors.

### Picking

This was tested for package 7b.

Times for one update after a change of the scene. The mesh has 49,928 triangles:

| Geometry of the sensor | `BOUNDS` | `GEOMETRY` | `GEOMETRY`, if the mesh changes |
|---|---|---|---|
| Line | 0.04 ms | 9 ms | 35 ms |
| 100 points | 0.12 ms | 63 ms | 99 ms |
| Sphere, `PrimitivePickSensor` | 0.04 ms | 7 ms | 34 ms |
| Sphere, `VolumePickSensor` | 0.03 ms | 1 ms | 29 ms |

The calculation of distances between convex shapes was also tested on its own, with about 526,000 random and regular cases, without a wrong result.

The tests found a problem in an earlier phase, which is fixed: face sets without a texture had no texture coordinates for `SoCallbackAction`.

### Cube maps

This was tested for package 7a.

A small scene with a reflecting sphere was drawn with 300 x 300 pixels and the Intel driver. With a generated cube map of 256 x 256 pixels for each side:

| Updates | Time for one frame |
|---|---|
| In each frame (`ALWAYS`) | about 8 ms |
| None | 0.5 ms |

The specification gives the sides of a generated cube map the orientation of the shape, but the coordinates for reflections that of the viewer. So the reflection is only correct if both have the same orientation.

The tests found three problems, which are fixed: memory was overwritten when an application had changed how OpenGL returns pixels, a shape was drawn wrongly once Coin started to cache the scene, and `VisibilitySensor`, from an earlier phase, was active for things behind the viewer of an `OrthoViewpoint`.

### Volumes

This was tested in Phase 6.

The example scenes and data of the Web3D archive were drawn, and compared by eye with the reference images of the specification.

| Reference image | Result |
|---|---|
| Iso surface, segmented, silhouette, boundary | Close |
| Default, edge | Same structure, but darker |
| Cartoon | Same structure, but lighter |
| Tone-mapped | Same colours, but less bright |
| Shaded | Same structure, but shinier |
| Composed, blended | Same structure, but another density of the colours |
| Maximum projection | Clearly different, see below |
| Opacity map | Not compared, as its transfer function is not known |

There were no example scenes for the boundary and tone-mapped styles, so these were put into the scene of the default style.

The images of the specification do not share one scale for opacity. Coin uses the opacity of a voxel for a distance as long as its shortest side.

The projections were also calculated directly from the data file with a separate script, without Coin's renderer. The average difference is 1.1 of 255 levels for the maximum, 0.3 for the minimum and 0.3 for the average. The largest is 19, for the maximum. The reference image looks like a local maximum projection, so it was probably made with another threshold.

Times for one frame of 512 x 512 pixels, with Intel HD Graphics 630:

| Scene | Time |
|---|---|
| 512 x 512 x 512 voxels: default, shaded, iso surface | 7, 17 and 16 ms |
| Backpack, 512 x 512 x 373 voxels | 34 ms |
| Shaded brain | 23 ms |
| Skull with an iso surface, ventricles | 9 ms |
| Two blended volumes with composed styles | 265 ms |

Two problems were found by these tests and fixed: textures leaked if an OpenGL context was destroyed before the scene, and a volume shown in two contexts was loaded again for each frame.

### CAD and shaders

These scenes were tested in Phase 5.

| Scenes | Number | Result |
|---|---|---|
| CAD scenes of the Web3D archive | 18 | Drawn and looked at. They look the same from each encoding which can be read |
| STEP scenes of the conformance archive | 5 | Drawn and looked at |
| Shader scenes of the Web3D archive | 2 | The files contain no shader code. Shapes are drawn with their material |
| Shader demos of the Castle Game Engine | 15 | 13 are drawn as expected, 1 is empty and 1 can not be read |

One `.x3dv` file of the CAD scenes is not valid on purpose, and gives an error. The `.x3dv` files of the two shader scenes are not valid either.

The [demo scenes](https://github.com/castle-engine/demo-models/tree/master/shaders) were changed for this test: names of variables which only that browser has were replaced with those of GLSL, and some of its own fields were removed. The empty scene needs geometry shaders and a node of that browser. The other one uses a type of field which X3D does not have.

A shader was also drawn in two OpenGL contexts, and compiled again in both.

### Writing and reading back

The 601 conformance scenes described below were written in each encoding and read back, and the result was compared with the original: nodes, fields, names, routes, prototypes and header.

| Results | Count | Reason |
|---|---|---|
| Same | 1,788 | |
| Different | 9 | Three scenes declare X3D version 4.0, and 3.3 is written |
| Different | 6 | One scene, which is in the list twice, uses an external prototype which can not be loaded |

The archive also has 500 of these scenes as binary files. Each was read by Coin, and also decoded with a separate script. The two agree for all 500.

### Conversion

161 Inventor and VRML models, most of them from the Coin source tree, were converted. For 146, the converted scene has the same triangles, normals and colours. The other 15 differ, mostly because of `SoImage`, the complexity setting, or invalid indices in the models. The shape of 3D text was not compared.

The VRML97 files of the conformance archive were converted, and compared node by node with the X3D version of the same scene in the archive.

| Scenes | Count |
|---|---|
| Same | 401 |
| Values are different | 179 |
| Not compared, as Coin can not read the VRML97 file | 21 |

Routes are the same in all scenes which were compared. The different values are mostly sensor descriptions and font styles which are missing in the VRML97 files.

The triangles of the VRML97 scenes were also compared before and after conversion. In Phase 4, 156 of 534 files differed. These differences were looked into in Phase 5, and none is an error in the conversion:

- Some surfaces are divided along another diagonal, or in another order.
- Coin's VRML97 nodes differ from the standard, for example in the order of a `TextureTransform`, the emissive colour of lines, and trying only the first URL of an `Inline`.
- Some texture images were missing in the test data. With them, 121 files differ, which has not changed since.

In Phase 5, all 534 files were also drawn before and after conversion. The pictures were different for 250, and each of these was looked at. This showed one problem in X3D, which is fixed: the background was drawn again for each transparent object.

### Conformance scenes

All 761 scenes of the Web3D [conformance archive](https://www.web3d.org/x3d/content/examples/ConformanceNist/index.html) were read and drawn, with ECMAScript, and none of them crashed. 760 pictures were compared by eye with the small pictures of the archive. One scene has none. The remaining differences have a known reason, such as smooth edges in small pixel textures, highlights which are calculated for each vertex, and other fonts.

The other formats of the same scenes were also drawn, and compared with the picture of the `.x3d` file by a program. The pictures count as the same if at most 0.5% of the pixels are different.

| Format | Drawn | Same | Different |
|---|---|---|---|
| Classic VRML (`.x3dv`) | 707 | 601 | 106 |
| Binary (`.x3db`) | 540 | 511 | 29 |
| VRML97 (`.wrl`), with the VRML97 nodes of Coin | 602 | 296 | 306 |

The differences which were looked at come from the files, which do not have the same contents in all formats, and for VRML97 from the older nodes of Coin. 55 more binary files were empty when they were downloaded. It is not known whether they are empty in the archive.

These problems were found and fixed:

- Scenes had the weak ambient light which is the default of Coin.
- Viewpoints, backgrounds, fog and navigation in `Inline` files were bound when a scene was read, and so were nodes made with `createX3DFromString()` and `createX3DFromURL()` when they were moved to another scene.
- `isProfileSupported()` and `getComponentLevel()` gave wrong answers for some profiles, and for components which were not compiled in.

Movies were not played, sounds were not listened to, and clicking and dragging in the scenes was not tried.

In Phase 7, 601 of the scenes were read, each from its `.x3d` and `.x3dv` file, and then run for a few frames. The results are the same as in Phase 3. In Phase 3, this was also done in the sanitizer build, without memory errors.

| Scenes for | Read | Same from both encodings | Files are different |
|---|---|---|---|
| Phase 1 | 317 | 263 | 54 |
| Phase 2 | 133 | 129 | 4 |
| Phase 3: text, extrusions, `LOD`, `Billboard`, `Collision` and `Fog` | 69 | 56 | 13 |
| Phase 3: sound, movies, scripts and prototypes | 82 | 59 | 23 |

In 91 of the 94 scenes which differ, the `style` of a `FontStyle` is commented out in the `.x3dv` file. With the style put back, 78 of them are the same. The other 13 also have a script with different comments in the two files, and in the last three scenes that is the only difference. The Phase 1 and 2 scenes did not differ before, as `Text` and `Script` were left out of both.

This compares the encodings with each other.

### Damaged files

A separate program made random changes to X3D files. It read each file in the sanitizer build, traversed the scene and ran its scripts. About half of the scenes were also written and read back. There were no crashes, memory errors or leaks in X3D, and every scene which was written could be read back.

| Made from | Files | Gave a scene |
|---|---|---|
| Package 7h: test scenes with its nodes, and those of earlier phases | 41,998 | 8,060 |
| Package 7g: test scenes with its nodes, and those of earlier phases | 34,035 | 6,547 |
| Package 7f: test scenes with its nodes, and those of earlier phases | 31,768 | 6,305 |
| Package 7e: test scenes with its nodes, and those of earlier phases | 23,261 | 4,769 |
| Package 7d: test scenes with its nodes, and those of earlier phases | 17,461 | 3,566 |
| Package 7c: test scenes with its nodes, and those of earlier phases | 27,671 | 5,832 |
| Package 7b: test scenes with its nodes, and those of earlier phases | 33,122 | 4,945 |
| Package 7a: test scenes with its nodes and those of Phase 6 | 27,339 | 3,309 |
| Phase 6, part 1: test scenes with its nodes | about 32,000 | not recorded |
| Phase 6, part 2: test scenes which also have volumes | 89,178 | 11,160 |

These scenes were read and traversed, but shaders and volumes were not drawn. For package 7a, another program changed 8,644 scenes and a DDS file with a cube map, and drew the 1,527 which could be read, also without a crash or leak in X3D. For package 7c, 10,865 scenes were changed this way, and the 3,568 which could be read were drawn, and picking and mouse events were tried in them, with the same result. For package 7d, these were 11,629 scenes and 2,769 which could be read, for package 7e, 45,534 and 9,149, for package 7f, 26,765 and 6,487, with a clock which moved, for package 7g, 60,492 and 12,713, and for package 7h, 55,513 and 13,567. A first run for package 7g found a crash with lists of contacts, which was fixed before these runs. It also showed that drawing any cylinder leaks 24 bytes in the graphics driver for each scene. This does not depend on physics. About half of the files with volumes were read before the last corrections to volume rendering. In earlier phases, 70,133 files were read in Phase 5 and 106,697 in Phase 4, including binary files of the conformance archive.

In Phase 6, another program damaged DDS, DICOM, NRRD and .vol files, and 867,000 of them were read without a crash or leak.

Earlier runs of this program in Phase 4 found two problems, which are fixed: an unknown field type in a prototype or script stopped debug builds, and names which were not valid UTF-8 were written as they were.

The undefined-behaviour check reported a shift of a negative number in the string hash of Coin, `src/base/string.cpp`, which is also on `master`. A debug build also stops if the first line of a file is an unknown header with a null byte, which is a problem in `SoInput` on `master`. Such headers were left out.

The conformance scenes and these programs are not part of the test suite.

### Exported symbols

| VRML97 | `master` | X3D off | X3D on |
|---|---|---|---|
| On | 23,999 | 23,999, identical | 32,402, only additions |
| Off | 21,918 | 21,918, identical | 30,321, only additions |

With scripting, physics and distributed simulation, 32,515 symbols are exported with VRML97 on. None of them are from QuickJS-ng or ODE. With X3D off, no X3D headers are installed.

### Type table compared with the ISO text

The type table is generated from the Web3D object model. All 233 nodes were compared with the field listings in ISO/IEC 19775-1:2013. The two differ in dozens of places, and the generator corrects the table to follow the ISO text. The few places where the object model was kept are explained in `src/x3d/tools/generate_x3d_typeinfo.py`. This comparison was done once with a separate script, and is not part of the test suite.

## Tests that already fail on `master`

These 19 tests fail on the test computer with and without the X3D work. The cause has not been investigated. They may be specific to its graphics driver.

| Tests | Count | Result |
|---|---|---|
| `ShadowDirectionalGLX_` `low`, `medium`, `high`, `boundaries`, `matrix` | 5 | Crash |
| `ShadowNegativeSpotGLX_` `low`, `medium`, `high`, `boundaries` | 4 | Crash |
| `ShadowClippingGLX_` `directional-normal`, `directional-custom`, `spot-normal`, `spot-custom` | 4 | Crash |
| `ShadowNestedStyleGLX_` `directional-normal`, `directional-custom`, `spot-normal`, `spot-custom` | 4 | Crash |
| `AlphaTestGLX_float` | 1 | Fails with the Intel driver |
| `CcListDiagnosticContracts` | 1 | Fails when one of its checks times out |

## Test computer

- Ubuntu 24.04.4, GCC 13.3.0, CMake 4.4.2, Ninja 1.11.1
- QuickJS-ng 0.19.0, for scripting
- ODE 0.16.2, for physics
- Intel HD Graphics 630, Mesa 25.2.8, OpenGL 4.6 compatibility profile
- Under Xvfb: Mesa 25.2.8 llvmpipe, OpenGL 4.5 compatibility profile

## Not covered yet

- **CI:** jobs for the VRML97 and X3D combinations are in the workflow but have not run. They start on a pull request to `master`, or by hand.
- **Windows and macOS:** not built or tested. CI has a Windows build for X3D without VRML97, but no macOS build with X3D on.
- **Interactive viewers:** rendering was checked with Coin's off-screen renderer only, and the sensors with simulated mouse and key events.
- **Using the conformance scenes:** they were drawn, but clicking and dragging in them was not tried.
- **Shaders:** tested with one graphics driver only. Bounding boxes and picking do not follow vertices which a shader moves.
- **Volumes:** tested with one graphics driver only. They are not drawn with the transparency type `SORTED_LAYERS_BLEND`, and are not sorted with transparent shapes which intersect them. The `phaseFunction` of `ShadedVolumeStyle` is not used.
- **Cube maps:** tested with one graphics driver and the software renderer. The DDS files were made for the tests, and no scene of another author was tried.
- **Distributed simulation:** not tried with another DIS program, or between two computers. The code for Windows has not been compiled.
- **Rigid body physics:** only tested with ODE 0.16.2 from the Ubuntu package, which was unpacked in a separate directory and not installed. Results were not compared with another X3D browser.
- **Humanoid animation and particles:** tested with one graphics driver and the software renderer. Joint limits are not applied.
- **NURBS:** the number of triangles does not depend on the viewer, and swept surfaces have no caps.
- **Geospatial nodes:** without a `GeoOrigin`, fields with single precision, such as `position_changed`, are only exact to about half a metre for places on the earth.
- **Layers and layouts:** no scene of another author was tried. Accumulation antialiasing is not used for layers which are drawn separately.
- **Pick sensors:** no scene of another author was tried. Curved shapes are picked as they are drawn, with flat facets.
- **Movies and sound:** Coin has no video decoder, so the movies in the conformance scenes were not played. Sound was not listened to.
- **Scripts:** the Java binding is planned for Phase 8. `importDocument` is not supported, and neither are the fields a script declares in Inventor format files.
- **VRML97 comparison:** VRML97 is covered by the existing tests. A comparison of the same VRML files with and without X3D is planned.
- **Other browsers:** files written by Coin have not been opened in another X3D browser.

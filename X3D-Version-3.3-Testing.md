This page describes how X3D support in Coin is tested, and the results for **Phase 4 (writing, binary files and conversion)**, commit `70dd62ae4` on branch `X3D-v3.3`. Results are from 24 December 2026.

So far, 88 nodes can be used: those of the Immersive profile. Files can be read and written in the XML (`.x3d`), Classic VRML (`.x3dv`) and compressed binary (`.x3db`) encodings, and Inventor and VRML97 scenes can be converted to X3D. The nodes of later phases are not supported yet. They are left out of the scene, with a warning.

> **Correction:** earlier versions of this page said that about two million damaged files were read in Phases 2 and 3 without a crash. Those results are withdrawn. The files were read from memory, where Coin did not recognize X3D because of a bug, so the X3D readers were not tested. The bug is fixed, and the test was repeated in Phase 4. See [Damaged files](#damaged-files).

## Results at a glance

- All X3D tests pass: 58, or 59 with scripting. With VRML97 off, the one which converts VRML97 scenes is skipped.
- 601 conformance scenes were written and read back in all three encodings. 1,788 of the 1,803 results are the same as the original.
- All 500 binary files from the conformance archive, which were made by another X3D tool, were read correctly.
- 106,697 damaged files were read without a crash, memory error or leak in X3D.
- None of Coin's existing tests newly fail in any combination of the VRML97 and X3D options, or with scripting.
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

The tests which draw need an OpenGL context. Without one, they are reported as skipped, except `X3D_scene`, which only leaves out its drawing checks. On a computer with no display, run `ctest` under `xvfb-run`.

### With memory checks

Release builds leave out Coin's internal assertions, so also run the X3D tests in a debug build with the address and undefined-behaviour sanitizers (GCC or Clang):

```sh
cmake -S . -B build-x3d-san -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DCOIN_BUILD_TESTS=ON -DHAVE_X3D=ON \
  -DCOIN_THREADSAFE=ON -DCOIN_ENABLE_SANITIZERS=ON
cmake --build build-x3d-san --target CoinX3DTest
ctest --test-dir build-x3d-san -R '^X3D_' --output-on-failure
```

With GCC 13, `X3D_touch`, `X3D_drag`, `X3D_anchor`, `X3D_externalfiles` and `X3D_browser` are reported as failed in this build, although their checks pass. The sanitizer reports the cast from `SoPath` to `SoFullPath` in `X3DPointer.cpp` and `X3DBrowser.cpp`, which is the usual way to get a full path in Open Inventor. Its message printer then leaks a few bytes, which is what makes the tests fail.

`X3D_text`, `X3D_convert`, `X3D_convertvrml` and `X3D_ecmascript` are also reported as failed on the test computer, because of memory which was allocated when Coin looked for a font with Fontconfig.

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
| `X3D_readfields` | Every field of all 88 nodes is read from both encodings |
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
| `X3D_convert` | Inventor scenes converted to X3D: shapes, materials, textures, lights, cameras, engines, and warnings for what is left out |
| `X3D_convertvrml` | VRML97 scenes converted to X3D. Skipped with VRML97 off |
| `X3D_ecmascript` | Only with scripting: the ECMAScript types and functions, errors in scripts, and the limits for endless loops, recursion and memory |
| `X3D_NoSymbolsWhenDisabled` | Only in Linux builds with X3D off: the shared library exports no X3D symbols |

## Phase 4 results

### Test suite

| VRML97 | X3D | Scripting | Tests | Passed | Skipped | Failed on `master` too | New failures |
|---|---|---|---|---|---|---|---|
| On | Off | Off | 1,165 | 1,146 | 0 | 19 | 0 |
| Off | Off | Off | 1,135 | 1,116 | 0 | 19 | 0 |
| On | On | Off | 1,222 | 1,203 | 0 | 19 | 0 |
| Off | On | Off | 1,192 | 1,172 | 1 | 19 | 0 |
| On | On | On | 1,223 | 1,204 | 0 | 19 | 0 |

For comparison, `master` at `4aed145f7` passes 1,145 of 1,164 tests with VRML97 on, and 1,115 of 1,134 with it off.

All five combinations compile with `COIN_STRICT_WARNINGS=ON`. The checks of all 59 X3D tests also pass in the sanitizer build. The only reports are those described under [With memory checks](#with-memory-checks).

### Writing and reading back

The 601 conformance scenes described below were written in each encoding and read back, and the result was compared with the original: nodes, fields, names, routes, prototypes and header.

| Results | Count | Reason |
|---|---|---|
| Same | 1,788 | |
| Different | 9 | Three scenes declare X3D version 4.0, and 3.3 is written |
| Different | 6 | One scene, which is in the list twice, uses an external prototype which can not be loaded |

The archive also has 500 of these scenes as binary files. Each was read by Coin, and also decoded with a separate script. The two agree for all 500.

### Conversion

161 Inventor and VRML models, most of them from the Coin source tree, were converted. For 143, the converted scene has the same triangles, normals and colours. The other 18 differ, mostly because of 3D textures, `SoImage`, the complexity setting, or invalid indices in the models. The shape of 3D text was not compared.

The VRML97 files of the conformance archive were converted, and compared node by node with the X3D version of the same scene in the archive.

| Scenes | Count |
|---|---|
| Same | 401 |
| Values are different | 179 |
| Not compared, as Coin can not read the VRML97 file | 21 |

Routes are the same in all scenes which were compared. The different values are mostly sensor descriptions and font styles which are missing in the VRML97 files.

The triangles of the VRML97 scenes were also compared before and after conversion. They are the same for 378 of 534 files. X3D and VRML97 nodes can divide a surface or use a texture's colour differently, but the 156 differences were not all looked into.

### Conformance scenes

601 scenes from the Web3D [conformance archive](https://www.web3d.org/x3d/content/examples/ConformanceNist/index.html) were read, each from its `.x3d` and `.x3dv` file, and then run for a few frames. The results are the same as in Phase 3, when this was also done in the sanitizer build, without memory errors.

| Scenes for | Read | Same from both encodings | Files are different |
|---|---|---|---|
| Phase 1 | 317 | 263 | 54 |
| Phase 2 | 133 | 129 | 4 |
| Phase 3: text, extrusions, `LOD`, `Billboard`, `Collision` and `Fog` | 69 | 56 | 13 |
| Phase 3: sound, movies, scripts and prototypes | 82 | 59 | 23 |

In 91 of the 94 scenes which differ, the `style` of a `FontStyle` is commented out in the `.x3dv` file. With the style put back, 78 of them are the same. The other 13 also have a script with different comments in the two files, and in the last three scenes that is the only difference. The Phase 1 and 2 scenes did not differ before, as `Text` and `Script` were left out of both.

This compares the encodings with each other. A sample of the scenes for Phase 1, and 36 of those for text, extrusions and fog, were also drawn and looked at. Nodes of later phases are left out of both results.

### Damaged files

A separate program made random changes to X3D files. It read each file in the sanitizer build, traversed the scene and ran its scripts. About half of the scenes were also written and read back. There were no crashes, memory errors or leaks in X3D, and every scene which was written could be read back.

| Made from | Files | Gave a scene |
|---|---|---|
| Test scenes in XML, Classic VRML and binary | 51,237 | 14,475 |
| Binary files of the conformance archive | 55,460 | 10,473 |

Earlier runs of this program in Phase 4 found two problems, which are fixed: an unknown field type in a prototype or script stopped debug builds, and names which were not valid UTF-8 were written as they were.

The undefined-behaviour check reported a shift of a negative number in the string hash of Coin, `src/base/string.cpp`, which is also on `master`. A debug build also stops if the first line of a file is an unknown header with a null byte, which is a problem in `SoInput` on `master`. Such headers were left out.

The conformance scenes and these programs are not part of the test suite.

### Exported symbols

| VRML97 | `master` | X3D off | X3D on |
|---|---|---|---|
| On | 23,999 | 23,999, identical | 27,887, only additions |
| Off | 21,918 | 21,918, identical | 25,806, only additions |

With scripting, 27,934 symbols are exported with VRML97 on. None of them are from QuickJS-ng. With X3D off, no X3D headers are installed.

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
| `AlphaTestGLX_float` | 1 | Fails |
| `CcListDiagnosticContracts` | 1 | Fails when one of its checks times out |

## Test computer

- Ubuntu 24.04.4, GCC 13.3.0, CMake 4.4.2, Ninja 1.11.1
- QuickJS-ng 0.19.0, for scripting
- Intel HD Graphics 630, Mesa 25.2.8, OpenGL 4.6 compatibility profile

## Not covered yet

- **CI:** jobs for the VRML97 and X3D combinations are in the workflow but have not run. They start on a pull request to `master`, or by hand.
- **Windows and macOS:** not built or tested. CI has a Windows build for X3D without VRML97, but no macOS build with X3D on.
- **Interactive viewers:** rendering was checked with Coin's off-screen renderer only, and the sensors with simulated mouse and key events.
- **Appearance of newer scenes:** the conformance scenes for Phase 2, and those for sound, movies and scripts, were not looked at.
- **Movies and sound:** Coin has no video decoder, so the movies in the conformance scenes were not played. Sound was not listened to.
- **Scripts:** the Java binding is planned for Phase 8. `importDocument` is not supported, and neither are the fields a script declares in Inventor format files.
- **VRML97 comparison:** VRML97 is covered by the existing tests. A comparison of the same VRML files with and without X3D is planned.
- **Conversion:** converted scenes were compared by their nodes and triangles, but not drawn and looked at. Files written by Coin have not been opened in another X3D browser.
- **Nodes of later phases:** conformance scenes are only checked for the nodes which are supported now.

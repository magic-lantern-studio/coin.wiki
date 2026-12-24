This page describes how X3D support in Coin is tested, and the results for **Phase 0 (Foundation)**, commit `2d1198358` on branch `X3D-v3.3`. Results are from 24 December 2026.

Phase 0 covers the `HAVE_X3D` build option, the X3D type table, seven field classes, and the nodes `Box`, `Group`, `Material` and `PositionInterpolator`. X3D files cannot be read yet, so there are no file format or conformance tests.

## Results at a glance

- The nine X3D tests pass, with VRML97 on and off.
- None of Coin's existing tests newly fail in any combination of the VRML97 and X3D options.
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

`X3D_render` needs an OpenGL context. Without one, it is reported as skipped. On a computer with no display, run `ctest` under `xvfb-run`.

### With memory checks

Release builds leave out Coin's internal assertions, so also run the X3D tests in a debug build with the address and undefined-behaviour sanitizers (GCC or Clang):

```sh
cmake -S . -B build-x3d-san -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DCOIN_BUILD_TESTS=ON -DHAVE_X3D=ON \
  -DCOIN_THREADSAFE=ON -DCOIN_ENABLE_SANITIZERS=ON
cmake --build build-x3d-san --target CoinX3DTest
ctest --test-dir build-x3d-san -R '^X3D_' --output-on-failure
```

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
| `X3D_NoSymbolsWhenDisabled` | Only in Linux builds with X3D off: the shared library exports no X3D symbols |

## Phase 0 results

### Test suite

| VRML97 | X3D | Tests | Passed | Failed on `master` too | New failures |
|---|---|---|---|---|---|
| On | Off | 1,165 | 1,146 | 19 | 0 |
| Off | Off | 1,135 | 1,116 | 19 | 0 |
| On | On | 1,173 | 1,154 | 19 | 0 |
| Off | On | 1,143 | 1,124 | 19 | 0 |

For comparison, `master` at `4aed145f7` passes 1,145 of 1,164 tests with VRML97 on, and 1,115 of 1,134 with it off.

All four combinations compile with `COIN_STRICT_WARNINGS=ON`. The nine X3D tests also pass in the sanitizer build, with no errors or leaks reported.

### Exported symbols

| VRML97 | `master` | X3D off | X3D on |
|---|---|---|---|
| On | 23,999 | 23,999, identical | 24,355, only additions |
| Off | 21,918 | 21,918, identical | 22,274, only additions |

With X3D off, no X3D headers are installed.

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
- Intel HD Graphics 630, Mesa 25.2.8, OpenGL 4.6 compatibility profile

## Not covered yet

- **CI:** jobs for the VRML97 and X3D combinations are in the workflow but have not run. They start on a pull request to `master`, or by hand.
- **Windows and macOS:** not built or tested. CI has a Windows build for X3D without VRML97, but no macOS build with X3D on.
- **Interactive viewers:** rendering was checked with Coin's off-screen renderer only.
- **VRML97 comparison:** VRML97 is covered by the existing tests. A comparison of the same VRML files with and without X3D is planned.
- **File reading and conformance scenes:** these start in Phase 1, with the `.x3dv` and `.x3d` readers.

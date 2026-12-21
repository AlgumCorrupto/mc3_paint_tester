# MC3 Car Paint addon + demo project

* `addons/mc3_car_paint/` - the addon (see its README). Classes: `MC3CarPaint`, `MC3CarPaintPanel`.
  Car paint, chrome and glass materials, rebuilt from an Xbox capture.
* `demo/` - demo scene using only the public API.
  * The default car is the 350Z reference model (`demo/model/350z.glb`). Its materials are named after the game's
    shaders, so car paint, chrome, glass and the black interior are applied per surface; everything else (masked chrome, aa trim, emissive
    lights, rubber, ...) keeps its own material. All six paint finishes (Gloss, Metallic, ColorShift, Pearlescent,
    Matte, Enamel) are selectable in the panel.
  * A paint tester shape and a sphere are available as alternatives (buttons in the panel).
  * Three chrome test pieces (rim, ball, exhaust tube) and three glass test pieces (smoked, headlight, brakelight)
    sit next to the car, assigned through the chrome / glass groups.

## Downloads
Pre-built Windows, Linux and macOS zips are attached to each [release](../../releases). They are built by
`.github/workflows/release.yml`: push a tag such as `v1.0.0` and the workflow exports the demo with Godot 4.7 and
publishes the release. It can also be started by hand from the Actions tab (zips are kept as workflow artifacts).
The macOS build is unsigned: right-click > Open the first time, or run `xattr -cr` on the app.

To build locally, install the matching export templates and run
`godot --headless --export-release "Windows Desktop" build/windows/mc3_paint_tester.exe`
(presets are in `export_presets.cfg`: `Windows Desktop`, `Linux`, `macOS`).

## Running from source
Open the folder in Godot 4.3+ (4.2 should work), let it import the glTF, press F5.
Drag = orbit, wheel = zoom.

## Credits
Model: "Paint tester" by tifaiter, https://sketchfab.com/3d-models/paint-tester-72688c1de13348199dda4899b261b5b7,
licensed CC-BY-4.0 (see `demo/model/license.txt`). The model is only used by the demo, not by the addon.

The demo uses `demo/textures/garage_panorama.jpg` (supplied by the project owner) as the env map source and as the scene
background. Check that image's licence before redistributing the project.
The 350Z reference model (`demo/model/350z.glb`) was supplied by the project owner; check its licence before redistributing the project.

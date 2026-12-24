LOW-POLY WINTER VILLAGE STARTER  -  version 1.0
by Mossbyte

16 free low-poly models for a snowy Christmas scene - two houses, a market stall, a
decorated Christmas tree, presents, a snowman, a street lamp, snowy pines and a cobbled
road tile. Snow is modelled into the geometry, and the windows, lanterns and fairy
lights glow at night through an emission map. Ready for Godot, Unity, Unreal and any
engine that reads GLB, FBX or OBJ.

This is a free sample of the Low-Poly Winter Village by Mossbyte (73 models, a Blender
file and a complete demo village).


FAB EDITION
-----------
On Fab the starter is offered per format: GLB, FBX and OBJ. Each of these downloads
contains the models in that format, the textures, models.csv and this README.
LowPolyWinterStarter_Complete_v1.0.zip (under Additional Files) contains everything:
all formats, the Godot 4 demo scene and the preview images. The folder list below
describes the complete download.


CONTENTS  (triangle counts in brackets; sizes: models.csv)
--------
Buildings   house_small_01 (1868), cabin_log_01 (1640)
Christmas   xmas_tree_large_01 (1808), present_01 (176), present_stack_01 (880),
            snowman_01 (738)
Props       market_stall_01 (1946), lamp_post_01 (584), bench_snowy_01 (292),
            fence_snowy_01 (144)
Nature      pine_snowy_01 (144), spruce_snowy_01 (204), rock_snowy_01 (80),
            bush_snowy_01 (80)
Terrain     road_straight_01 (1240), ground_snow_01 (440)


FOLDERS
-------
models/glb/          GLB (glTF 2.0) with the palette and the emission map embedded.
                     Best choice for Godot; also Unity (glTFast) and Unreal.
models/fbx/          FBX, palette embedded. Unity and Unreal.
models/obj/          OBJ + MTL; the MTL points to ../../textures/palette.png.
textures/            palette.png (64x64 colours) and palette_emission.png (the glowing
                     cells: lit windows, lantern glass, fairy lights).
previews/            a preview render of every model (JPG).
godot/               winter_starter_demo.tscn (a small demo street with day and night),
                     scripts/day_night.gd, scripts/fly_camera.gd and
                     materials/MossbytePalette.tres (palette + emission, ready to use).
models.csv           every model with its category, triangle count and size.


TECHNICAL NOTES
---------------
- 80-1946 triangles per model, flat shaded, triangulated, one material for everything.
- Scale: 1 unit = 1 metre. Pivot: centre of the base, the model sits on the ground (y = 0).
- Up axis: Y in all formats.
- Colours come from one 64x64 palette through UVs. Keep it crisp: set the texture filter
  to Nearest (Godot: Filter = Nearest; Unity: Filter Mode = Point) and, if colours bleed
  far away, turn off mipmaps.
- Night lighting: palette_emission.png has the same layout as palette.png and is black
  except for the cells that should glow. Use it as the emission map with emission colour
  white. A strength around 0.5 looks like warm lit windows by day; 3-5 at night.
- The snow on roofs, trees, fences and props is real geometry, so it needs no shader and
  looks the same in every engine.
- road_straight_01 is a 4 x 4 m tile running along the model's local Z axis, so tiles
  join end to end. fence_snowy_01 is a 2 m section with a post at each end.
- Buildings: the door side faces the model's local +Z axis (Vector3.MODEL_FRONT in Godot).
- Same palette as the full Low-Poly Winter Village and the Mossbyte Low-Poly Nature
  packs, so models from all of them can share one material and one texture.


GODOT 4 QUICK START
-------------------
1. Copy the whole "LowPolyWinterStarter" folder into the root of your project
   (so the path is res://LowPolyWinterStarter/...). The fbx and obj folders contain a
   .gdignore file, so Godot skips them (no duplicate imports).
2. Wait for the import to finish, double-click godot/winter_starter_demo.tscn in the
   FileSystem dock and press F6 (Run Current Scene).
3. In the demo: hold the right mouse button to look around, W/A/S/D to move, Q/E to go
   down/up, Shift to move faster, mouse wheel to change speed, N to switch between day
   and night. (If the keys do nothing, click into the game window first.)
4. In your own scenes: use godot/materials/MossbytePalette.tres as the material (or as
   material_override), or add godot/scripts/day_night.gd to a Node3D and call
   set_night(true).


UNITY QUICK START
-----------------
1. Drag the models/fbx folder and the textures folder into Assets.
2. Select an FBX > Materials tab > Extract Textures (or create one Lit material), set
   palette.png as the Base Map, tick Emission and set palette_emission.png as the
   emission map with colour white. Use that one material on every model.


UNREAL QUICK START
------------------
Import the FBX (or GLB) files, then in the material connect palette.png to Base Color and
palette_emission.png (multiplied by a scalar parameter, 1-5) to Emissive Color. Set both
textures to Nearest filtering (Texture Group: 2D Pixels).


BLENDER
-------
File > Import > glTF 2.0 and pick the files in models/glb. Set the image texture
interpolation to Closest if the colours look blurry up close.


AI DISCLOSURE
-------------
These models and the palettes were generated procedurally by Blender Python scripts
written with the help of an AI model, then reviewed and tested by a human. The listing
is marked "Created with AI" on Fab.


LICENSE
-------
Licensed under the Fab Standard License (free on Fab). The terms are in the Fab End User
License Agreement: https://www.fab.com/eula
See also LICENSE.txt. Credit ("Low-Poly Winter Village Starter by Mossbyte") is
appreciated but not required.

Questions, bugs or requests: contact Mossbyte through the Fab listing.

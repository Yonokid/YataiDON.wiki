`Chara3D` loads, animates and draws the 3D Don-chan characters. Models, animations, faces and accessories come from the skin's `Models/` folder; every part is posed from a shared `Models/animations.glb` and rendered through the gfx layer with a custom outline pass.

## AnimIndex

The animation set is addressed by `AnimIndex` and follows the order of `animations.glb`, which holds two blocks:

- `0`-`25` in-song and menu basics, `26`-`51` their mirrors.
- `52`-`109` entry, costume change, revive, item, kusudama, result, song-select exit and swing animations, `110`-`167` their mirrors.

`set_anim` takes the unmirrored index. When `mirror` is set it plays the authored 2P version if one exists (`DON_ENTRY1P_*` -> `DON_ENTRY2P_*`, `DON_KUSU1P_*`, `DON_GENERAL1P_*`, `DON_FUKKATU1P_SUCCESS`, `DON_SELECT1P_*`, `DON_RESULT_FAILURE[_LOOP]` -> `DON_RESULT2P_FAILURE[_LOOP]`), otherwise the mirrored copy. Asking for a 2P animation directly plays it as is, so an unmirrored 2P Don can use it. `set_mirror` and `use_default_pose` replay the animation as it was asked for. An index missing from the skin's `animations.glb` falls back to `DON_NORMAL`.

| Value | Description |
|---|---|
| `DON_NORMAL` | Idle loop, one cycle per 3 beats |
| `DON_SABI` | Sabi (chorus) idle loop, one cycle per 6 beats |
| `DON_GENERAL_LOOP` / `DON_GENERAL_JUMP` | Generic loop / jump |
| `DON_MISS`, `DON_MISS6`, `DON_MISS_NORMAL` | Miss reactions, play once |
| `DON_COMBO`, `DON_FULL_COMBO`, `DON_FULL_GAGE` | Combo and gauge celebrations, play once |
| `DON_BIND`, `DON_SABI_START` | Bind / sabi entry, play once |
| `DON_FUKKATU_START`, `DON_FUKKATU_LOOP` | Revival start and loop |
| `DON_BALLOON_LOOP`, `DON_BALLOON_NOBEAT` | Balloon loops; `DON_BALLOON_LOOP` runs at double speed |
| `DON_BALLOON_SUCCESS`, `DON_BALLOON_FAILURE` | Balloon result, play once |
| `DON_ENTRY_IN`, `DON_ENTRY_LOOP` | Entry entrance and idle |
| `DON_SELECT_LOOP`, `DON_SELECT_PANELUP`, `DON_SELECT_PANELDOWN` | Song-select idle and panel moves |
| `DON_NORM_UP`, `DON_NORM_DOWN`, `DON_NORM_LOOP` | Normal-mode transitions |

## Constructors

```cpp
Chara3D(std::string& model_name, bool mirror = false, bool use_skin_config = false);
Chara3D(std::string& head_name, std::string& body_name, bool mirror = false, bool use_skin_config = false);
```
The first form loads one costume from `Models/cos/<model_name>.glb`. The second composes a character from `Models/body/<body_name>.glb` plus `Models/head/<head_name>.glb`; the head part is face-plane-normalised so head art lines up with the body.

Both forms then load `Models/animations.glb`, and the face sheet `Models/face/face_000000.png`, and start in `DON_NORMAL`. `Models` has no inheritance mechanism of its own, so each path resolves against the child skin first and falls back to the parent's.

`use_skin_config` applies `tex.chara_3d_config` (the `chara_3d` block of `texture.json`: `scale`, `rot_x`, `rot_y`, `rot_z`). Without it the default `Chara3DConfig` is used.

`mirror` flips the Y rotation and the accessory, so P2 faces the other way.

## Materials

The GLB's own JSON is parsed to classify materials by name and `extras.shaderType`:

| Class | Detection | Rendering |
|---|---|---|
| Recolor | `shaderType == "taikoEffectChangeColors"` | Recoloured by `set_don_colors` |
| Face | `shaderType == "taikoEffectFace"`, or the first material named `body_027000_02_*` (the mini don on body 30, ちびどん) | Gets the face texture, so it follows face animations and makeup; never recoloured; vertex colours reset to white, since the default shader tints by them; drawn after the opaque meshes and before the alpha-blended sheets |
| Additive | name contains `_aa_add` | Additive, white diffuse |
| Cutout | `_color_s_cus_` without `_a_ab` | Alpha-tested (`cutout.fs`) |
| Blend | `_a_ab`, or glTF `alphaMode: BLEND` and not cutout | Alpha-blended after the face |
| Two-sided | name contains `cullnone` | Drawn without back-face culling |

Material indices that do not exist in the imported model are dropped.

## Appearance

```cpp
void apply_face(int face_index);
void set_paint(int index);
void set_body_texture(fs::path& texture_path);
void set_face_rim_texture(fs::path& texture_path);
void set_puchi(int index);
void set_don_colors(Color body, Color face, Color rim);
void set_tint(Color color, float amount);
```
- `apply_face` switches the face material to a frame of the current face sheet. Frames are square and stacked vertically; the frame size is the sheet width.
- `set_paint` swaps the face sheet for the makeup sheet `Models/paint/<index>.png` (same 12-frame layout), keeping the current frame. Every face sheet, `face_000000` included, draws the bare face at 3/4 of the frame so makeup can reach past it; to match, each face plane is loaded at 4/3 of its plate (0.137 for heads, a costume's own plate otherwise), except body 30's mini don, whose art is drawn at that size already. `index <= 0` goes back to `Models/face/face_000000.png`. `make_chara_from_player_data` applies `PlayerData::chara_paint_index`.
- `set_body_texture` / `set_face_rim_texture` replace the `RGB_don_color_S_CUS_0x10000001_` and `don_FACEHIP_color_S_CUS_0x10000001_` material textures.
- `set_puchi` loads an accessory from `Models/acce/<index>.png` (two frames stacked vertically). `index <= 0` removes it. It bobs beside the character and is tinted with the character.
- `set_don_colors` recolours every `taikoEffectChangeColors` texture pixel by pixel: blue-ish pixels become `rim`, green-ish `face`, everything else `body`; near-grey and near-black pixels are left alone.
- `set_tint` drives the outline shader's `tintColor` / `tintAmount`: `tintAmount` darkens the character (miss streaks) and `tintColor` adds on top of it (the full-gauge glow). The tint is applied to the puchi as well.

## Animation control

```cpp
void set_bpm(float bpm);
void set_anim(AnimIndex idx);
void set_mirror(bool value);
void set_rotation(float x, float y, float z);
void use_default_pose(bool mirror);
int get_anim_count() const;
std::string get_anim_name(int idx);
```
- `set_bpm` sets the frame pacing. `DON_NORMAL` runs at 3 beats per cycle, `DON_SABI` at 6, `DON_BALLOON_LOOP` at half a beat per cycle.
- `set_anim` starts an animation at frame 0. `DON_ENTRY_IN` is redirected to `DON_ENTRY_LOOP` and `DON_FUKKATU_START` to `DON_FUKKATU_LOOP`. Animations whose name contains `loop` (plus normal, sabi, balloon-no-beat, kusudama-no-beat, miss6 and `fukkatu_face01`) loop, except the kusudama `loop`, which is a one-shot pump per hit; everything else plays once and returns to the previous looping animation, except `DON_ENTRY1P_OUT` and `DON_SELECT1P_OUT` (and their 2P versions), which stop on their last frame until the next `set_anim`.
- `set_mirror` switches sides while keeping the current frame and elapsed frame time.
- `set_rotation` and `use_default_pose` set the model rotation; `use_default_pose` restores the default `Chara3DConfig`.
- `get_anim_count` / `get_anim_name` expose the loaded animation set.

The expression comes from the animation itself: `animations.glb` keys the face frame (`0`-`11`) into the `EXTRA` bone's x translation, multiplied by 100. The track is read straight from the glb when it is loaded, sampled at 60 fps like the poses, and each applied pose sets the matching face, so expressions stay in step with the motion at any playback speed.

## Update and Draw

```cpp
void update(double current_ms);
void draw(float x, float y, float scale_mul = 1.0f);
```
`update` advances the skeleton frame when enough time has passed for the current BPM (animations from the second block play at the glTF's own 60 fps length instead; single-frame poses there hold for one beat), and applies the pose and its face.

Models with a `swing_puro_null` bone (cos 4, ヘリコプター) have a spinning rotor. The export weights the rotor to `BODY` instead of that bone, so the rotor is every mesh piece (triangles joined through shared or co-located vertices) lying wholly above the bone's parent. `update` turns it twice a second around the vertical axis through `swing_puro_null`, rotating its bind-space positions and normals, so the character redraws every frame while it is on screen.

`draw` renders the body and the accessory. The body is drawn into an off-screen render target covering only the character's screen rectangle (at the platform supersample factor), runs the outline/FXAA pass, then composites it; when render textures are unavailable or the camera is rotated it falls back to a full-screen target. `scale_mul` scales the character and the outline thickness.

`tex.options[SCO::DISABLE_CHARA_3D]` (`disable_chara_3d` in `skin_config.json`) makes `draw` a no-op, which is how skins that ship 2D character art replace the models. The entry costume board is also skipped in that case.

## Helper

```cpp
std::unique_ptr<Chara3D> make_chara_from_player_data(const PlayerData* pd, bool mirror = false,
                                                     bool use_skin_config = false);
```
Builds a character from a `PlayerData`: a costume (`Models/cos/<chara_cos_index>.glb`) when `chara_is_costume` is set, otherwise a head/body pair from `chara_head_index` / `chara_body_index`. The accessory (`chara_acce_index`) is applied in both cases; colours and face are left to the caller. Screens that show a player use this ([[objects-game-player|game player]], [[objects-entry-player|entry player]], [[objects-song-select-player|song select player]], [[objects-result-player|result player]], the entry preview, dan and total result, reward shop, retry, AI battle).

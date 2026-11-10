`AttractScene` is the live attract-mode scene shown during `TitleState::ATTRACT_CAMERA`: the camera background, the camera cloud and the two Bana adverts. It is one Lua object (`Scripts/title/attract_scene.lua`) that owns the sub-objects; C++ only drives its lifetime.

## AttractScene

```cpp
AttractScene();
~AttractScene() override;
```
Loads the `AttractScene` class with no arguments. The script requires `title/attract_camera`, `title/camera_cloud` and `title/bana_advert` and creates one camera, one cloud and two advertisements. The destructor calls the script's `close`, which stops the camera feed and frees its resources. Copying is deleted.

```cpp
void update(double current_ms);
void draw();
bool is_finished();
```
- `update` advances the camera, cloud and both adverts.
- `draw` draws them in that order, with the adverts at `(34, 157)` and `(1011, 157)` in the shipped script.
- `is_finished` returns the camera's finished flag (the camera runs for a fixed loop), defaulting to `true` if the script is missing or errors.

## Role in the title flow

[[scenes-title|Title]] creates the object lazily when the attract loop enters `TitleState::ATTRACT_CAMERA` and resets it when the state ends. `scene_manager` then advances to `TitleState::TOURNAMENT` when the network reports a tournament, otherwise back to `TitleState::OP_VIDEO`, so the whole attract loop (op video → caution board → attract video → camera scene) repeats.

Nothing else in C++ reads or draws the scene; all layout and animation is skin Lua.

Related: [[objects-title-attract-announce|AttractAnnounce]], [[objects-title-warning-screen|WarningScreen]], [[objects-title-tournament-attract|TournamentAttract]].

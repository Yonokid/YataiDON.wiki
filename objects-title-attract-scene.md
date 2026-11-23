`AttractScene` is the live attract-mode scene shown during `TitleState::ATTRACT_CAMERA`: the camera background, the camera cloud and the two Bana adverts. It is one Lua object (`Scripts/title/attract_scene.lua`) that owns the sub-objects; C++ only drives its lifetime.

## AttractScene

```cpp
AttractScene();
~AttractScene() override;
```
Loads the `AttractScene` class with no arguments. The script requires `title/attract_camera`, `title/camera_cloud`, `title/camera_song_board` and `title/bana_advert` and creates one camera, one cloud, the recommended-song board and two advertisements. The destructor calls the script's `close`, which stops the camera feed and frees its resources. Copying is deleted.

```cpp
void update(double current_ms);
void draw();
bool is_finished();
```
- `update` advances the camera, cloud and both adverts.
- `draw` draws them in that order, with the adverts at `(34, 157)` and `(1011, 157)` in the shipped script.
- The recommended-song board (`CameraSongBoard`) waits 4 s, then asks `network.popular_songs()` (Hiroba's ten most played songs, see [[libs-network]]) and picks one at random: the cloud fades out, the board's genre bar and tab roll for 1 s and land on the song's genre, then the title appears over the bar. The おすすめ circle shows a random costume face from the attract's face set: one of 12 (`Graphics/camera_faces/m<N>/face.png`, 5×4 atlases, outside `Graphics/title` so the title screen does not auto-load them), picked at random per attract and shared with `CameraFaces`.
- `CameraFaces` (`Scripts/title/camera_faces.lua`, owned by the camera) turns on `camera.detect_faces` and tracks each detected face (a detection joins the face whose centre is within 0.6 face widths, otherwise starts a new one). A new face gets the kisekae smoke (`camera/face_smoke`, 5 frames at 70 ms) and, from 140 ms, a random costume from the same set, 3.1× the face width, following the face with 100 ms easing. A face not detected for 500 ms fades out over 150 ms. Offline, or until the list arrives, the board stays hidden and the cloud keeps running.
- `is_finished` returns the camera's finished flag (the camera runs for a fixed loop), defaulting to `true` if the script is missing or errors.

## Skins without the camera

A skin's `AttractScene` does not have to use the camera. YataiDON14 plays one of three scenes at random, each
built from Hiroba data and ending at once when its data does not arrive within 2 s (offline or empty):

- the most played songs (`network.popular_songs()`), ranks 10 to 1;
- the player leaderboard (`network.top_players()`), rating and a title by rating band, counted down to 1st;
- the two newest songs (`network.new_songs()`) on signboards, then in a firework.

## Role in the title flow

[[scenes-title|Title]] creates the object lazily when the attract loop enters `TitleState::ATTRACT_CAMERA` and resets it when the state ends. `scene_manager` then advances to `TitleState::TOURNAMENT` when the network reports a tournament, otherwise back to `TitleState::OP_VIDEO`, so the whole attract loop (op video → caution board → attract video → camera scene) repeats.

Nothing else in C++ reads or draws the scene; all layout and animation is skin Lua.

Related: [[objects-title-attract-announce|AttractAnnounce]], [[objects-title-warning-screen|WarningScreen]], [[objects-title-tournament-attract|TournamentAttract]].

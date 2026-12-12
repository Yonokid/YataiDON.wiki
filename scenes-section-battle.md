`SectionBattleGame` is the shared game screen of the two section battles: [[scenes-ai-battle|AI battle]] and [[scenes-online-battle|online battle]]. It plays the chart on two lanes, splits it into sections, and wins or loses each section by the judgment margin. The subclasses supply only the opponent.

Inherits from [[scenes-game-2p|Game2PScreen]]. Source: `src/scenes/section_battle.{h,cpp}`.

## Members

| Member | Type | Description |
|---|---|---|
| `overlay` | `optional<AIBattleOverlay>` | Battle art, see [[objects-game-ai-battle-overlay]] |
| `section_starts`, `section_count`, `current_section` | — | Section boundaries |
| `note_section` | `unordered_map<int, int>` | Note index → section |
| `tallies[2]`, `player_total`, `section_won`, `sections_won` | — | Per-section counts and results; index `SELF` (0) and `OPPONENT` (1) |
| `match_over` | `bool` | The last section has closed |
| `card_hold` | `bool` | The loading card is holding the chart |

`human()` and `opponent()` return the two `Player`s by seat. The player occupies their own seat and the opponent the other.

## Subclass hooks

| Hook | Default | Called |
|---|---|---|
| `start_match()` | nothing | After the sections are set up, when the chart is initialized |
| `update_opponent()` | nothing | Every frame after the 2P update, before the tallies |
| `on_section_closed(int margin)` | nothing | For each closed section, with its margin |
| `on_match_over()` | nothing | Once, when the last section closes |
| `opponent_angry()` | `false` | Passed to the overlay's clash effect |
| `opponent_through_ms()` | infinity | Chart time up to which the opponent's lane is final |
| `tied_section_won()` | true | Whether a section with a zero margin counts as won |
| `match_won()` | won more than half | The match result the overlay shows |

## Modifiers and chart

`get_player_modifiers()` gives both seats the player's own modifiers, copies the player's `subdiff` onto both and disables kusudama.

`initialize_chart()` copies the player's `SessionData` into the other seat so both parse the same chart, then calls the base. After that it sets up the sections, calls `start_match()` and applies the overlay layout.

Sections are set up from the note and barline times, including branches. `ai_section_count()` / `ai_section_starts()` split the chart, and every note index is mapped to its section. The tallies are reset, the gogo flame and puchi markers are hidden, and the overlay is reset.

The overlay layout only applies when the overlay is loaded. It drops the background and movie and moves both characters onto the stage. It enables the rainbow arc and hides the ending animations. The player's gauge gets the skin's `AIGauge` script. The opponent's gauge, score counter and lane badges are hidden, and its lane switches to the AI layout.

## Sections

`update_tallies()` recounts both seats' sections every frame, from the players' note judgments and drumroll hits. It also sums the player's sections into `player_total`.

`current_territory()` returns the current section's margin, from `ai_territory_margin()` over the judged notes of both seats.

`close_finished_sections()` closes every section whose end (plus `Timing::BAD_EASY`) has passed on the local clock and on `opponent_through_ms()`. The player wins a section when the margin is positive, or zero with `tied_section_won()`, and the run was not skipped. A negative margin or a skip adds to `sections_lost`. The result is stored in `section_won`, `on_section_closed()` is called and the overlay marks the section. When the last section closes, `on_match_over()` runs once and the overlay shows the match result.

## Update and draw

`on_screen_start()` runs the base and loads the `ai_battle` and `gauge_ai` texture folders. It then creates the overlay, resets it and applies the layout.

`update()` first applies the loading hold. With the `ai_wait_loading_card` skin option, the clock is paused while the opening card is up and all input is dropped. Then the base 2P update runs. If it did not change screens and both players exist, `update_opponent()` runs, the tallies are recounted and finished sections are closed.

`draw()` falls back to the normal 2P draw when the overlay is not loaded. Otherwise it:

1. clears to black and draws the overlay's back layer with the clamped territory;
2. moves both stage characters to either side of the overlay's border;
3. draws the clash effect, the section progress and the front layer;
4. draws the lanes, both scoreboards, the opponent's arcs and the finale.

`SongInfo` goes to `SC::AI_GAME_SONG_INFO` when the skin defines it, otherwise through the normal overlay.

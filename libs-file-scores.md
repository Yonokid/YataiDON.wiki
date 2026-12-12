`src/libs/file/scores.{h,cpp}` is the local SQLite store for scores, player profiles, cosmetics, dan attempts and the chart parse cache. One global manager is available as `scores_manager`.

```cpp
void init_scores_manager(bool gen3);
extern ScoresManager* _scores_manager_ptr;
inline ScoresManager& get_scores_manager();
#define scores_manager get_scores_manager()
```

`init_scores_manager()` is called once at boot. It opens `scores.db`, or `scores_gen3.db` when `[general] score_method` is `gen3`; the two scoring methods keep separate databases. Calling it again deletes the previous manager. `scores_manager` asserts if used before initialisation.

## Database

The schema version is `PRAGMA user_version`. Tables created on first open:

| Table | Contents |
| --- | --- |
| `players` | One row per access code: username, title, title background, dan, gold/rainbow, modifiers, neiro, character colours and part indices |
| `songs` | Five hashes per chart set (`hash_0`…`hash_4`), title and subtitle |
| `scores` | Every play: player, hash, difficulty, crown, rank, score, good/ok/bad, drumroll, max combo, `played_at`, modifiers JSON |
| `song_cache` | Per chart file: mtime, size, five hashes, title/subtitle variants, levels, and a `version` |
| `dan_scores` | One row per dan attempt: course id, title, dan index, odai result, score, gauge length, arrival, `played_at` |
| `dan_score_songs` | Maps each song of a dan attempt to its normal `scores` row |
| `ai_section_wins` | Per song/difficulty/player section wins and totals |

`players.username` is `UNIQUE`; a missing player row is inserted on first lookup with a default name (`Don-chan` for `"0"`, `Kat-chan` for `"1"`, otherwise `Player <id>`), suffixing the name on collision.

### Migrations

`ScoresManager` migrates old databases in place at construction: v2 adds the profile/cosmetic columns, then `played_at` and `modifiers` on `scores`, v5 converts integer player ids to string access codes, later steps add `modifier_skip` and the `*_seen` flags, and 24-digit numeric ids are truncated to 20. `song_cache` columns added later (`titles`, `subtitles`, `levels`) are created with harmless `ALTER TABLE` attempts.

`SONG_CACHE_VERSION` in `scores.h` is bumped whenever hashes or metadata change, which forces every chart to be parsed again. It is currently `4`.

## Scores

```cpp
std::optional<Score> get_score(const std::string& hash, int difficulty, const std::string& player_id);
Score save_score(const std::string& hash, int difficulty, const std::string& player_id, Score score,
                 int64_t played_at, const std::string& modifiers_json, int64_t* out_score_id = nullptr);
std::unordered_map<std::string, int> get_play_counts(const std::string& player_id);
```

`get_score()` reads the in-memory best-score cache (`(hash, difficulty, player_id) -> Score`), not SQLite. `save_score()` always inserts a new `scores` row, then keeps the row in the cache only if the crown or score is better than the cached one; `out_score_id` receives the inserted row id or `-1`. `get_play_counts()` returns saved plays per difficulty hash for a player.

`Score` is `{crown, rank, score, good, ok, bad, drumroll, max_combo}`. `rank_for_score()` maps a score to `Rank` in the usual 600k/700k/800k/900k/950k/1M bands.

```cpp
int apply_remote_scores(const std::vector<RemoteScore>& scores, const std::string& player_id);
void apply_remote_dans(const std::vector<RemoteDan>& dans, const std::string& player_id);
void export_to_hiroba(const std::string& access_code, const std::string& player_id);
void py_taiko_import(const fs::path& old_db_path);
```

`apply_remote_scores()` writes a remote score only when it beats the local one (crown first, then score). `apply_remote_dans()` adds a `dan_scores` row for a course when the server's best result, score or arrival beats the local one. `export_to_hiroba()` sends every stored score of the player to `network.import_scores()` as one JSON request (60 s timeout); the entry screen calls it when a card account is imported. The server clears the import flag only after it stored the scores, so a failed send is retried at the next login. `py_taiko_import()` imports a PyTaiko database by matching its song names to locally parsed charts; it has no automatic call site in the current tree.

## Hashes and paths

```cpp
void add_path_binding(const fs::path& path, const std::array<std::string, 5>& hashes);
std::array<std::string, 5> get_hashes(const fs::path& path);
std::string get_single_hash(const fs::path& path);
std::optional<fs::path> get_path_by_hash(const std::string& single_hash);
std::optional<fs::path> get_path_by_diff_hash(const std::string& diff_hash);
void add_song(const std::array<std::string, 5>& hash, const std::string& title, const std::string& subtitle);
void remap_hashes(const std::unordered_map<std::string, std::string>& old_to_new);
```

A path binding fills three maps: path to the five hashes, the concatenation of the five to path, and each non-empty difficulty hash to path. `remap_hashes()` rewrites `scores.hash` and the `songs.hash_*` columns in one transaction and reloads the cache.

## Profiles and cosmetics

`PlayerData` is the whole profile: id, username, title and background, dan (`-1` = none), gold/rainbow, the five modifiers, neiro index, three character colours, and the character part indices (`head`, `body`, `cos`, `is_costume`, `paint`, `face`, `acce`).

```cpp
std::optional<PlayerData> get_player_data(const std::string& player_id);
void save_player_data(const PlayerData& player);
std::vector<std::string> get_player_ids();
void migrate_player_id(const std::string& old_id, const std::string& new_id);
bool has_scores(const std::string& player_id);
bool first_visit(const std::string& player_id, const char* seen_column);
void clear_guests();
```

`get_player_data()` creates a default row if the id is unknown. `migrate_player_id()` moves a player and its scores, dan rows and guest state to a new id. `has_scores()` is true when the player has any `scores` or `dan_scores` row. `first_visit()` returns `true` once per player and column (`practice_help_seen`, `reward_info_seen`, `ai_intro_seen`) and marks it seen.

Guest seats (`guest_id(slot)` / `is_guest_id()`) never touch SQLite: `get_player_data()` synthesises a `Guest` profile in `guest_data`, `save_score()` and the dan/ai/first-visit writes return early, and `clear_guests()` drops the state at the end of a credit.

## Dan

```cpp
std::optional<DanRecord> get_dan_record(const std::string& player_id, const std::string& course_id);
void save_dan_score(const std::string& player_id, const std::string& course_id, const DanResultData& rd, int arrival);
void save_ai_section_wins(const std::string& hash, int difficulty, const std::string& player_id, int won, int total);
std::string dan_song_hash(const DanSongEntry& song);
std::string dan_course_id(const std::vector<DanSongEntry>& songs, const std::vector<Exam>& exams);
```

`get_dan_record()` returns the best attempt for a course. `save_dan_score()` appends one attempt and links each song's normal score row. `dan_course_id()` is a SHA-256 over the songs' chart hashes, difficulties and exams, so a course is identified by its contents rather than its title.

## Transactions

`begin_transaction()`, `commit()` and `rollback()` wrap `BEGIN TRANSACTION` / `COMMIT` / `ROLLBACK` and log failures. The shared score and path maps are guarded by `maps_mutex`; SQLite itself is used from the calling thread.

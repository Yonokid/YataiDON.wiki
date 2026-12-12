`src/libs/network/network.{h,cpp}` is the Hiroba client. A single global `NetworkClient network` talks to the backend over HTTP and keeps all in-flight requests asynchronous so the game loop never blocks. The matching server lives in `hiroba/`; see [[Source-Architecture|Source Architecture]].

## Compile switch

`NETWORK_ENABLED` is defined only when both `NETWORK_URL` and `NETWORK_AUTH_KEY` were configured (from `.env` or CMake) and the target is not Emscripten. Without it:

- `NetworkClient` compiles to no-op stubs: every submit and fetch returns an empty result, `is_online()` is always `false`, and `update()` does nothing.
- Online play, card login, score sync and Hiroba cosmetics are unavailable; local profiles and scores still work.

The HTTP library itself is gated separately by `YATAIDON_HAS_HTTP`, which CMake defines for non-Emscripten builds that link cpr (the PS5 build does not). The [[libs-updater|updater]] needs only that macro, so skins can still update on a build without Hiroba credentials.

`NETWORK_URL` is the base URL with trailing slashes stripped. `NETWORK_AUTH_KEY` is embedded at build time, lightly obfuscated, and used to sign requests.

## Authentication

Every request carries `signed_headers(method, path, params)`:

| Header | Value |
| --- | --- |
| `X-Timestamp` | Unix seconds |
| `X-Nonce` | 32 random hex characters |
| `X-Signature` | Hex HMAC-SHA256 of `METHOD\nPATH\nk=v&...\nTIMESTAMP\nNONCE`, keyed with the auth key |
| `X-Client-Version` | `CLIENT_VERSION`, set from the CMake project version |

The signed parameter list is a `std::map`, so parameters are canonicalised in key order. Most calls also send the same values as query parameters and/or a form payload.

Android builds pass `android_ca()` as the SSL options; it loads the platform CA store so HTTPS works with the NDK's curl.

`OnlineSocket` (`online_socket.{h,cpp}`) opens the online battle WebSocket with libcurl's `curl_ws_*` API on a worker thread. The handshake carries the same signed headers for `GET /online/ws` with `access_code`. `send()` queues text frames and `receive()` drains whole incoming ones, and `close()` sends anything still queued before the close frame. libcurl answers server pings by itself but only flushes that pong on the next send, so an idle socket sends an empty unsolicited pong every 5 s. Without it, uvicorn's keepalive (20 s ping, 20 s to answer) drops a quiet socket after about 40 s. `OnlineSocket::available()` requires the client to be online and libcurl to list `wss`. cpr's bundled curl gets it from `ENABLE_WEBSOCKETS` in `cmake/deps.cmake`, and Linux system curl has it already. Builds without network support always report it unavailable.

## Online state

```cpp
void update(double current_ms);
bool is_online() const;
bool is_outdated() const;
bool is_tournament() const;
bool tournament_offline() const;
bool probe_online();
void start_probe();
bool probing() const;
std::vector<std::string> active_campaigns() const;
const std::string& news() const;
```

`update()` is called every frame. It polls a `/health` heartbeat at most every 120 seconds, and on each response updates:

- `online` (HTTP 200),
- `outdated` (`min_client_version` above `CLIENT_VERSION`),
- `tournament` and the campaign list,
- the news ticker message (`news()`, empty when offline; Lua `network.news()`),
- the current Kinotake team leader.

`probe_online()` is the blocking startup check (1.5 s timeout); `start_probe()` is the non-blocking version and reports through `probing()` / `is_online()`. Everything is disabled when `[network] online_play` is false, even in a network-enabled build.

`active_campaigns()` returns nothing while offline or when the current screen sets the `DISABLE_CAMPAIGNS` option.

## Endpoints

| Endpoint | Method | Used for |
| --- | --- | --- |
| `/health` | GET | Heartbeat, minimum version, tournaments, campaigns, news ticker, Kinotake totals |
| `/user` | GET | Whole profile (`fetch_user`, including per-account `settings`, `favorites` and `recent`), scores (`fetch_scores`), import flag |
| `/register_user` | POST | Create an account from a username (and optional card idm) |
| `/update_username` | POST | Rename |
| `/update_settings` | POST | One per-account preference: `skin`, `language`, `modifier_*`, `neiro_index` |
| `/update_song_list` | POST | Replace the account's whole `favorites` or `recent` list |
| `/update_costume` | POST | Save character/costume selection |
| `/update_paint` | POST | Save makeup (site only; owned makeup, or any with the unlock-all checkmark) |
| `/submit_score` | POST | One play: score fields, input log, modifiers, gauge, judge params |
| `/submit_dan` | POST | One dan attempt with its per-song rows |
| `/song_ranking` | GET | Top three (name, score, crown) for a chart hash. The client sends player 1's access code, and hiroba limits the list to the scope that player chose on the website (public, friends or rivals); friends are players they follow, rivals are mutual follows |
| `/friends/follow` | POST, DELETE | Follow or unfollow a player by public id (website only) |
| `/friends` | GET | Following, followers and rivals of the caller (website only) |
| `/most_played_songs` | GET | Ten most played songs (all time); fetched once per session by `popular_rank(hash)` (1-10, 0 when unranked or offline, -1 while loading) or `popular_songs()` (title in the configured language + genre, nullptr while loading; Lua `network.popular_songs()`) |
| `/leaderboard` | GET | Players by rating; fetched once per session by `top_players()` (the first 20 rated players as `{name, rating}`, nullptr while loading or offline; Lua `network.top_players()`) |
| `/new_songs` | GET | The newest songs by the commit that added their chart (`limit`, 2 here); fetched once per session by `new_songs()` (title in the configured language + genre, nullptr while loading or offline; Lua `network.new_songs()`) |
| `/replay` | GET | Replay input log and player data by score id |
| `/poll_jump` | GET | Operator-requested song jump and replay jump |
| `/gacha` | POST | Puchichara gacha |
| `/kinotake` | POST | Kinotake play result |
| `/don_points` | POST | Don point tally per scored song |
| `/medals` | POST | Medal claim; `online_battle=true` doubles it |
| `/revive_result` | POST | Whether a revive succeeded |
| `/ai_battle` | GET/POST | AI battle status and result |
| `/online/ws` | WebSocket | Online battle: matchmaking, song choice, live input relay and the final claims (`OnlineSocket`); see [[scenes-online-battle]] |
| `/enso_battle` | GET/POST | Battle mode progress (`fetch_battle_status`) and song result (`submit_battle`); see [[scenes-enso-battle]] |
| `/reward_shop`, `/reward_shop/buy` | GET/POST | Reward shop lineup and purchase |
| `/campaign_costume` | POST | Unlock a campaign costume |
| `/rewards` | GET | Owned cosmetics |
| `/import_scores` | POST | One-time import of the local `scores.db` as a JSON array in one request (`import_scores`); the server stores the rows without an input log and clears the import flag |

## API shape

```cpp
std::optional<RemoteUser> fetch_user(const std::string& access_code);
std::vector<RemoteScore> fetch_scores(const std::string& access_code);
void submit_score(const std::string& hash, int difficulty, const std::string& access_code, const Score& score,
                  const InputLog& input_log, int64_t played_at, const std::string& modifiers_json,
                  bool chara_is_costume, int chara_cos_index, const std::string& source_folder = "",
                  int gauge = -1, const std::optional<JudgeParams>& judge_params = std::nullopt);
void submit_dan(const std::string& access_code, const std::string& course_id, const DanResultData& rd,
                int arrival); // per-song hashes come from rd.course.songs
void update_settings(const std::string& access_code, const std::string& key, const std::string& value);
void push_modifiers(const std::string& access_code, const PlayerData& player);
void update_song_list(const std::string& access_code, const std::string& kind,
                      const std::vector<std::string>& hashes);
```

`fetch_user()` is one blocking `GET /user` for username, title, colours, costume, makeup (`chara_paint`, null = none), the account's `settings` map (`skin`, `language`, `modifier_*`, `neiro_index`) its `favorites` / `recent` song hashes, and its dan badge (`dan`, `gold`, `rainbow`) with the best result of every dan course played (`dan_clears`); `RemoteUser` has optional fields and an `import_requested` flag. The older single-field helpers (`fetch_username`, `fetch_title`, `fetch_chara_colors`, `fetch_costume`, `fetch_title_bg`) still exist and read the same endpoint.

`push_modifiers()` posts the six modifier rows and `neiro_index` through `update_settings()` when the panel closes; both are blocking, so callers run them on a detached thread. `update_song_list()` posts the whole list as a JSON array of the client's song hashes (`get_single_hash`), sent whenever a favorite or a recent song changes on a guest_mode cabinet.

Scores are submitted with a JSON input log (`map_to_json`) and `modifiers_to_json`; `played_at` is Unix seconds. `fetch_scores()` returns `RemoteScore { hash, difficulty, Score }` for [[libs-file-scores|ScoresManager::apply_remote_scores]].

Long-running requests are stored as `cpr::AsyncResponse` members and drained in `update()`: score submit, dan, gacha, Kinotake, don points, medals, revive, AI battle, battle mode, shop, replay, leaderboard and heartbeat. Results land in the matching `take_*()` method (`take_replay_result`, `take_gacha_result`, `take_song_jump_result`, …). Pending counters (`kinotake_pending()`, `don_points_pending()`, `reward_shop_pending()`, `ai_battle_pending()`) let screens wait for a response.

The leaderboard caches per hash and coalesces concurrent requests, including a queued "next" hash.

## Card reader and accounts

Card scans are handled by the entry/title screens, not by `NetworkClient`: a scan resolves to an access code, which becomes `config.network.access_code_1` or `_2`. While a scanned card owns a seat, `global_data.card.overridden[slot]` is set so `save_config()` writes the previous configured code back instead of the card's. Seats joined without a card use `guest:<n>` ids (`is_guest_id()`); guest profiles and scores never touch SQLite or the server. See [[libs-optional-card-reader|Card Reader]].

## Update notice

The heartbeat reads `min_client_version` from `/health`; an older client shows the `Update available` toast. Downloading and installing updates is the [[libs-updater|updater]]'s job.

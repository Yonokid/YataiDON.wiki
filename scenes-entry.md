The entry screen is where players join, log in, pick a mode and optionally open the costume menu. It owns up to two seats, each with its own drum, character model and nameplate, and it hands off to song select, practice select, settings, the reward shop or a campaign.

It is constructed with the name `"entry"`, which the base `Screen` class uses to load the skin's textures and sounds.

## EntryState

| Value | Description |
|---|---|
| `SELECT_SIDE` | Picking 1P / 2P / cancel on the side-select panel |
| `SELECT_MODE` | Browsing the mode carousel |
| `SELECT_COSTUME` | A seat has a costume menu open |
| `WAITING` | Idle attract state before anyone joins; the initial state |
| `NAME_ENTRY` | The name picker is up for a new account |
| `CAMPAIGN` | The campaign menu is up |
| `BNCOIN` | The BanaCoin popup is up (practice cost or shop refusal) |
| `PRACTICE_HELP` | The one-time practice explanation is up |
| `ENTRY_INFO` | The one-time reward-shop explanation is up |

## EntryScreen

Inherits from `Screen`.

### Members

| Member | Type | Description |
|---|---|---|
| `state` | `EntryState` | Current phase |
| `side` | `int` | Highlighted side: 0 = 1P, 1 = cancel, 2 = 2P |
| `is_2p` | `bool` | Both seats are joined |
| `players` | `vector<unique_ptr<EntryPlayer>>` | Joined seats, at most two |
| `box_manager` | `unique_ptr<BoxManager>` | The shared mode carousel; owns the selected `Screens` target |
| `lua_entry` | `unique_ptr<EntryScript>` | Skin-side drawing (`entry` Lua) |
| `nameplate` | `Nameplate` | Preview nameplate for the seat being chosen |
| `chara`, `wait_chara[2]` | `unique_ptr<Chara3D>` | Preview model on side select; models for the waiting panels |
| `coin_overlay`, `allnet_indicator`, `kinotake_indicator`, `network_msg`, `entry_overlay` | objects | Global HUD, login banner, campaign badge |
| `timer` | `unique_ptr<Timer>` | Phase countdown, restarted by `start_timer()`: 60 s in `WAITING` (back to title), 15 s in side select (joins the highlighted side, P1 for the middle), 60 s in mode select (picks a mode). A second player joining reuses the running mode timer |
| `name_entry_`, `campaign_menu_`, `bncoin_popup_`, `practice_help_`, `entry_info_` | `unique_ptr` | Popups, created on demand |
| `pending_login_`, `pending_login_slot_`, `after_login_` | `future<RemoteLogin>`, `int`, `function<void()>` | In-flight online login |
| `login_ready_`, `local_login_` | `bool` | A login finished for the next join / join without registering |
| `used_cards_`, `pending_card_hex_` | `vector<string>`, `string` | Cards already consumed, card scanned on the title |
| `wait_idle_since_` | `double` | Last input in `WAITING`, drives the AFK popup |

`RemoteLogin` is the result of the background login: `ok`, `code`, `replaced_code` (a placeholder code that was registered and replaced), `card`, `user` and `scores`.

### Lifecycle

```cpp
void on_screen_start() override;
Screens on_screen_end(Screens next_screen) override;
std::optional<Screens> update() override;
void draw() override;
```

`on_screen_start()` calls the base, resets the medals, sets the kinotake indicator to the `"entry"` variant, builds a new `BoxManager` (seeded with `global_data.entry.join_pending`), and enters `WAITING`. It resets every popup and the login state, clears the campaign unless this is a resume (`entry.join_pending` / `entry.campaign_resume`), starts the network probe when online, adopts a card scanned on the title, requests the card reader on a worker thread, loads a preview nameplate from the local database, starts the 60 s waiting timer, starts the `entry` Lua script in side-select mode, builds the P1 preview model (playing `DON_ENTRY1P_SELECT` into `DON_ENTRY1P_SELECT_LOOP`) and plays `bgm`. A pending second-player join or campaign resume jumps straight to its state.

`on_screen_end()` sets `global_data.credit.guest` (any exit other than `TITLE` with guests only), stops the entry and name-select music, abandons an in-flight login (the future is parked so the screen is not blocked), stops the card reader, then calls `Screen::on_screen_end()`.

### Update

```cpp
std::optional<Screens> update() override;
```

Each frame:

1. `Screen::update()`, then collects a finished `pending_login_` with `finish_login()`.
2. Joins with a card scanned on the title, then polls the card reader. A card is accepted only when no login/probe is running, no popup is open, a seat is free and the card has not already been used. An accepted card plays `card_read`; a card already used, or one the server refuses to register, plays `card_error`.
3. Advances the all-net icon, kinotake badge, network banner (`clear_reading` while a login or probe runs), entry overlay, `entry` Lua, name picker, box manager and the timer. Name entry, popups, a login or probe in flight and a chosen box hold it (`Timer::hold`), so it resumes where it stopped; on expiry `on_timeout()` runs after the update. Then the nameplate, preview model, waiting models and each `EntryPlayer`.
4. `update_campaign()` can return `Screens::CAMPAIGN`. On the first frame in `SELECT_MODE` it checks `network.active_campaigns()`: `kinotake` goes straight to the campaign screen, any other campaign opens `CampaignMenu`.
5. Box manager requests open the costume menu (`SELECT_COSTUME`), the reward shop (`open_reward_shop()`) or the BanaCoin popup.
6. Popup completion: the BanaCoin popup charges `BNCOIN_PRACTICE_COST` (100) and starts practice; `EntryInfo` continues to the reward shop; `PracticeHelp` starts the selected box.
7. A costume menu closing returns to `SELECT_MODE`.
8. When `box_manager->is_finished()`, the screen waits for the mode voice line to finish, then leaves for `box_manager->selected_box()`. For `Screens::REWARD_SHOP` it first records the resume seats (`leave_for_campaign()`) and sets `global_data.credit.reward_shop_from_entry`.
9. Once the join cloud animation ends, plays the `select_mode` voice once. If the skin has `waiwai_adv` and does not disable Waiwai, that voice plays first and `select_mode` follows when it ends.
10. Finally `handle_input()`.

### Input

```cpp
std::optional<Screens> handle_input();
```

Input is ignored entirely while a login or the network probe is running. Popup states (`NAME_ENTRY`, `BNCOIN`, `PRACTICE_HELP`, `ENTRY_INFO`, `CAMPAIGN`) forward kat left/right and don confirm to their object.

- `WAITING`: Insert starts an online login and then side select; a don on a free seat joins it (`join_by_drum()`), which is a local-only login when guest mode is on or auto-login is off.
- `SELECT_SIDE`: don confirms. With a joined player it just moves to `SELECT_MODE`; with no player it returns to `TITLE`. Kat moves the highlight between the two sides and cancel.
- `SELECT_MODE`: a don on the free seat's drum joins that seat; otherwise each `EntryPlayer` forwards its input to the box manager.
- `SELECT_COSTUME`: each open costume menu handles its own input.
- With exactly one seat joined, Insert while online joins the other seat through a placeholder account.

The screen's touch mode is `SCREEN` (no touch drum), and it reads taps with `handle_touch()` first:

- `WAITING`: a tap anywhere is a don, joining player 1.
- `SELECT_SIDE`: tapping `side_select/1P`, `cancel` or `2P` picks that side and confirms it. The side the joined player already holds is ignored.
- `SELECT_MODE`: once the boards are ready, tapping the highlighted board confirms it for the first joined player (`EntryPlayer::confirm()`); tapping another board plays `kat` and steps the selection there (`BoxManager::move_to()`).
- Every other state: `press_touch_drum()`, so popups and the costume menu take taps as left kat, don or right kat by screen third.

### Login

```cpp
bool login_slot(const std::string& card_hex, std::function<void()> then);
void finish_login(RemoteLogin remote);
void finish_slot(int slot, const PlayerData& pd);
void join_with_card(const std::string& card_hex);
```

`login_slot()` resolves the seat from the joined players, takes the access code for that seat and decides whether the network is used at all. Offline (or a local join) reads `scores_manager` and finishes immediately. Online it launches `network.register_user()` for cards and placeholder codes, then `fetch_user()` and, when `network.sync_scores` is on, `fetch_scores()` on a worker thread.

`finish_login()` runs on the main thread: it stores a card's new code (remembering the old one in `global_data.card.prev_code` so the title screen can restore it), migrates a replaced placeholder id, overlays the server's username, title, title background, costume, accessory and character colours onto the local `PlayerData`, takes the server's dan badge when it is higher than the local one, imports scores and dan results when `network.sync_scores` is on, saves it, and asks for a name when the account is fresh and still called `Player…`/`Don-chan…`. It also applies the account's modifier settings over the local row (clamping a neiro index the skin does not have), and on a `guest_mode` cabinet writes the account's favorites and recently played into `song_list_<access_code>.txt` with `write_account_song_lists()`. When a seat is not chosen yet the name request is deferred to `join_player()`.

### Draw

```cpp
void draw() override;
```

1. `lua_entry->draw_background()`.
2. Every joined player's drum.
3. State content: the waiting panels plus their character models (`lua_entry->draw_waiting()`), the side-select panel with its buttons, preview model and nameplate, the mode carousel (also kept visible under the BanaCoin and info popups), the campaign menu, or the open costume menus.
4. `lua_entry->draw_footer(p1_joined, p2_joined)`.
5. Each player's nameplate and indicator.
6. `lua_entry->draw_player_entry()` unless the name picker is up, then any open popup.
7. A black rectangle while the box manager's transition is finished and no mode voice is playing.
8. The kinotake badge, network banner, idle timer, entry overlay, coin overlay and all-net icon.

The mode carousel, drums, character models and every panel are drawn by the skin's Lua; the screen only supplies state, positions (`tex.chara_xy("entry")`, `tex.nameplate_xy("entry")`) and input.

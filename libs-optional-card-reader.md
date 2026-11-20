`src/libs/optional/card_reader.{h,cpp}` and `src/libs/optional/libnfc/reader.cpp` implement arcade card readers for account login. Scanning is owned by the title and entry screens; the network layer only sees the resulting access code.

## Compile gates

`CARD_READER_ENABLED` is defined only when `NETWORK_ENABLED` is on and the target is a desktop POSIX or Windows build (not Android, iOS, Emscripten or PS5). Without it the screens compile out the reader code entirely, even if `[card_reader] enabled` is set.

The serial reader is always part of that build. The libnfc backend is added when libnfc is found (`YATAIDON_LIBNFC=AUTO`) or required (`ON`), and defines `YATAIDON_HAS_LIBNFC`. With `AUTO` and no libnfc, only `backend = "serial"` exists.

## Configuration

| Key | Meaning |
| --- | --- |
| `enabled` | Open a reader at all |
| `backend` | `serial` (default) or `libnfc` |
| `port` | Serial device, default `/dev/ttyUSB0`; on Windows a `/dev/...` default makes the reader scan `COM1`–`COM32` |
| `baudrate` | `38400` or `115200`; anything else falls back to `38400` |
| `device` | libnfc device string; empty means libnfc's default |

The reader is only opened while `[network] online_play` is true; an offline scan does nothing.

## Types

```cpp
namespace card_reader {
    enum class CardType { NONE, MIFARE, FELICA, ERROR, NFC_UID };

    struct CardInfo {
        CardType type = CardType::NONE;
        std::string card_id;     // uppercase hex
        uint32_t mifare_uid = 0; // MIFARE only
        bool valid = false;
    };

    struct CardDetected { CardInfo card; };
}
```

`card_id` is the account key sent to the server:

| Reader | Value |
| --- | --- |
| MIFARE / Aime | 10-byte Aime id from block 2, 20 hex characters |
| FeliCa | 8-byte IDm, 16 hex characters |
| libnfc | card UID (4, 7 or 10 bytes) as hex |

## Reader interface

```cpp
class Reader {
public:
    virtual ~Reader();
    virtual bool start_polling() = 0;
    virtual void stop_polling() = 0;
    virtual bool is_polling() const = 0;
    virtual void set_led_color(uint8_t r, uint8_t g, uint8_t b);
    virtual void led_reset();

    void set_accepting_cards(bool accepting);
    std::optional<CardDetected> take_event();
};
```

Polling runs on a worker thread. `report_card()` only queues a card when it differs from the card already present, so holding a card does not repeat the event; a removal clears the present card. `set_accepting_cards()` is the main-thread gate: changing it discards the pending event, clears the present card, and bumps a generation counter so a scan still in flight cannot deliver a stale card. `take_event()` consumes the queued event once.

The serial `CardReader` also exposes:

```cpp
bool initialize(const std::string& port, int baudrate = 38400);
```

It resets the reader, resets the LEDs, and then polls both MIFARE and FeliCa. The serial framing uses `0xE0` as the sync byte and `0xD0` as the escape byte; the command set covers reset, radio on/off, poll, LED colour/reset, and MIFARE select/authenticate/read.

## Opening

```cpp
class ReaderOpener {
public:
    void request(const std::string& port, int baudrate, const std::string& backend = "serial",
                 const std::string& device = "");
    std::optional<std::unique_ptr<Reader>> take();
};
ReaderOpener& reader_opener();
```

Opening scans COM ports or resets a device, which takes seconds. `ReaderOpener` therefore runs one attempt on a `std::async` worker. `request()` is ignored while an attempt is running or its result is untaken; `take()` returns `nullopt` while it runs, then the reader (or `nullptr` if none was found). This is why the title and entry screens can both ask without probing the ports twice.

`backend = "libnfc"` calls `open_libnfc_reader(device)`; an unknown backend logs an error and yields no reader.

## Use in the screens

The title screen opens the reader for the attract loop; the entry screen opens it when a seat is free, starts polling, and turns the LED white. A detected card is matched against `used_cards_` for the credit, the LED turns green, and the card id becomes the access code for the joining seat. `global_data.card.overridden[slot]` then makes `save_config()` keep the previously configured code instead of persisting the card. A seat that joins without a card uses a `guest:<n>` id, which never writes scores or profiles.

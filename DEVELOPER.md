# WiFiCom — Developer Documentation

Developer-facing reference for the **wificom-lib** firmware: what it is, how it works, and the `wificom` package API.

- **User-facing docs** (building, setup, connecting apps): <https://docs.wificom.dev/>
- **This file** is for people who will read, build on, or extend the firmware — or build apps that talk to a WiFiCom over the cloud.

## Table of Contents

1. [Overview](#1-overview)
2. [Repository layout](#2-repository-layout)
3. [Workflow](#3-workflow)
4. [Core concepts](#4-core-concepts)
5. [API reference](#5-api-reference)
6. [Configuration files](#6-configuration-files)
7. [Recipes](#7-recipes)
8. [Building, linting & testing](#8-building-linting--testing)

---

## 1. Overview

**WiFiCom** is CircuitPython firmware for a Raspberry Pi Pico W (and other RP2040 boards) that turns the board into a *wireless D-Com / A-Com* for electronic toys. It bridges apps (web, iOS, w0rld, NacaBattle) to physical toys (Digimon V-Pets, Legendz Talispod/Talisdam, D-Scanner, etc.) through the `wificom.dev` cloud.

Where a D-Com/A-Com talks to a toy over a USB cable, a WiFiCom talks to the toy over the same physical interface (IR / 3-prong / talis) but reaches *apps* over WiFi + MQTT. The toy side is handled by **dmcomm-python**; the app/cloud side is handled by this firmware.

### The four load-bearing concepts

| Concept | What it is | Where |
|---|---|---|
| **DigiROM** | The unit of work: a toy command parsed from a string, executed on the physical toy, producing a `result`. | `dmcomm.protocol`, `main.execute_digirom` |
| **Modes** | The operating state: Menu, WiFi, Serial, Punchbag, Settings, Drive, Dev. Chosen at boot, persisted in sleep-memory across reboots. | `modes.py` |
| **Transport** | How commands/results move: **MQTT** (WiFi mode), **USB CDC serial** (Serial mode), or none (Punchbag). | `mqtt.py`, `main.run_*` |
| **Real-Time Battle (RTB)** | Two WiFiComs coordinate a live toy-vs-toy battle, exchanging DigiROMs over a dedicated MQTT topic. | `realtime.py`, `mqtt.rtb` |

### Layering

```
hardware:    board_config.py · led_hardware.py · sound.py · wifi_picow.py
core logic:  main.py · modes.py · mqtt.py · realtime.py · punchbag.py
user-facing: ui.py · status.py · settings.py
metadata:    version.py · version_info.py · import_secrets.py
```

The key external dependency is **dmcomm-python** (pinned in `sources.json`), which provides the `Controller` (toy hardware) and `protocol` (DigiROM parsing). Everything in this repo is a thin layer on top of it plus the app/cloud transport.

### Jargon glossary

| Term | Meaning |
|---|---|
| **D-Com / A-Com** | The USB cable units this firmware replaces: community designs (D-Com by BladeSabre, A-Com by Ben\|Katsu) that connect a toy's battle prongs to a computer. Serial mode speaks the same command strings as an A-Com. |
| **V-Pet / DMOG** | Bandai virtual pets — the original Digital Monster ("DMOG"); the pronged toys driven by `V1-*` DigiROMs. |
| **Punchbag** | Standalone mode: a menu of configurable DigiROMs from `digiroms.txt`, with no transport (see [§4.3 Transport](#43-transport)). |
| **Talispod / Talisdam** | Legendz toys, connected via the `talis` interface; they get their own RTB battle type. |
| **D-Scanner** | Infrared barcode-scanner toy; its barcodes are DigiROMs like `BC1-…`. |
| **w0rld / NacaBattle** | Community apps that connect to a WiFiCom over the cloud (alongside the web and iOS apps). |

For toy and app names in general, the user docs at <https://docs.wificom.dev/> are the reference.

---

## 2. Repository layout

The tree below is file-by-file; for the same files grouped by role, see the [layering view](#layering) in §1.

```
wificom-lib/
├── boot.py                  # Runs at boot: sets mode, read-only/drive, disables USB HID
├── code.py                  # Main entry: init LEDs → main.main(leds)
├── board_config.py          # Per-board pin map + WiFi backend selection
├── version_info.py          # name/version/variant (version+variant re-set by build CI)
├── secrets.example.json     # Template for secrets.json (WiFi + MQTT credentials)
├── digiroms.txt             # Punchbag menu: tab-indented DigiROM tree
├── sources.json             # Build inputs: CircuitPython + lib versions
├── lib/
│   └── wificom/             # The firmware package
│       ├── __init__.py
│       ├── main.py          # Orchestration + mode runners + DigiROM execution
│       ├── modes.py         # Mode selection (sleep-memory backed)
│       ├── mqtt.py          # MQTT connection, topics, callbacks, RTB data
│       ├── realtime.py      # Real-time battle state machines
│       ├── punchbag.py      # DigiROM tree parser
│       ├── ui.py            # Screen, buttons, beeps, menus
│       ├── status.py        # Status display + battery monitor
│       ├── settings.py      # Persistent user settings (config.json)
│       ├── led_hardware.py  # PWM LED + neopixel
│       ├── sound.py         # PIO speaker
│       ├── version.py       # Version info (screen / TOML / dict)
│       ├── import_secrets.py# Loads secrets.json
│       ├── wifi_nina.py     # Nina/ESP32 WiFi backend (stub: Wifi = None)
│       └── wifi_picow.py    # Pico W WiFi → MQTT client
├── tests/                   # pytest suite (punchbag parser)
├── README.md                # Intro + links to user docs
├── CHANGELOG.md             # Release history
├── LICENSE.txt
├── .pylintrc                # Pylint config (§8)
└── .github/workflows/       # pylint.yml · pytest.yml · CP image build (§8)
```

---

## 3. Workflow

### 3.1 Control flow

```mermaid
flowchart TD
    BOOT["boot.py<br/>button C + sleep-memory mode"] --> CODE["code.py → main.main(leds)"]
    CODE --> SETUP["main(): Controller pins · Settings · UI · StatusDisplay"]
    SETUP --> ENTRY{"mode requested<br/>by software?"}
    ENTRY -->|Yes| DIRECT["requested mode"]
    ENTRY -->|No| MENU["main_menu()"]
    DIRECT --> DISPATCH["dispatch: branches[mode]()"]
    MENU --> DISPATCH
    DISPATCH --> WIFI
    DISPATCH --> SERIAL
    DISPATCH --> PUNCH
    DISPATCH --> SETTINGS

    WIFI["run_wifi()"] --> W1["WiFi + MQTT connect<br/>subscribe wificom-input"]
    W1 --> W2["loop: get message →<br/>process_new_digirom → execute →<br/>send_digirom_output"]
    W2 -.->|RTB active| W3["RTB state machine<br/>(realtime.py)"]

    SERIAL["run_serial()"] --> S1["loop: serial_readline →<br/>process_new_digirom → execute"]
    PUNCH["run_punchbag()"] --> P1["DigiROM_Tree(digiroms.txt)<br/>menu-select → execute loop"]
    SETTINGS["run_settings()"] --> ST1["version · sound · delay · drive · UF2"]

    EXEC["execute_digirom()<br/>controller.execute(rom) on toy<br/>→ result → UI + MQTT/serial"]
    W2 --> EXEC
    S1 --> EXEC
    P1 --> EXEC
```

**Boot → entry.** `boot.py` runs first: it disables USB HID and the status bar, then decides the mode:

| Button C at boot | Stored mode | Result |
|---|---|---|
| held | — | **Dev**; CIRCUITPY made writable |
| not held | Drive, *requested* by software | **Drive** kept; CIRCUITPY made writable |
| not held | Drive, not requested | → **Menu** |
| not held | Dev or Unknown | → **Menu** (the request flag doesn't save them) |
| not held | anything else (Menu, WiFi, …) | kept as-is |

`code.py` then lights the LEDs and calls `main.main(leds)`.

**Dispatch.** `main()` builds the `Controller`, `Settings`, `UserInterface`, and `StatusDisplay`, then dispatches. If the mode was *requested* (software called `mode_change_reboot`), it jumps straight to that mode; otherwise it shows the **main menu**. If no display is present, it falls back to serial mode. When a mode returns (e.g. you exit WiFi by holding C), control falls back to the main menu.

### 3.2 WiFi DigiROM round-trip

This is what an app actually experiences in WiFi mode:

```mermaid
sequenceDiagram
    autonumber
    participant App as App (web / iOS / w0rld)
    participant Broker as wificom.dev (MQTT)
    participant Dev as WiFiCom (Pico W)
    participant Toy as Physical toy

    App->>Broker: publish {digirom, application_id, api_response} → wificom-input
    Broker->>Dev: on_app_feed_callback()
    Dev->>Dev: process_new_digirom() → dmcomm.protocol.parse_command()
    Dev->>Toy: controller.execute(rom)  (IR / prong / talis)
    Toy-->>Dev: rom.result
    Dev->>Broker: publish {output, application_uuid, device_uuid, ...} → wificom-output
    Broker-->>App: result (if subscribed to wificom-output)
    Note over Dev,Broker: idle: keep-alive every ~5s (payload quirk: see §5.3)<br/>RTB active: heartbeat "RTB" every ~10s
```

### 3.3 Real-Time Battle (RTB) flow

An app starts an RTB by publishing a `topic_action: "subscribe"` message. The device joins the shared RTB topic, and the two sides run the `realtime.py` state machines, each executing DigiROMs on its own toy and relaying the results to the partner.

```mermaid
sequenceDiagram
    autonumber
    participant Host as WiFiCom (host)
    participant Broker as wificom.dev (MQTT)
    participant Guest as WiFiCom (guest)

    Host->>Broker: subscribe RTB topic (topic_action=subscribe)
    Guest->>Broker: subscribe same RTB topic
    loop state machine (realtime.py)
        Host->>Host: scan own toy (scan_str)
        Host->>Broker: send_message() → RTB topic
        Broker->>Guest: on_realtime_battle_feed_callback()
        Guest->>Guest: execute received DigiROM on own toy
        Guest->>Broker: send_message() → RTB topic
        Broker->>Host: partner's result
    end
```

---

## 4. Core concepts

### 4.1 DigiROM

A DigiROM is a `dmcomm.protocol` command object. Its lifecycle:

- **Parse** it from a string with `dmcomm.protocol.parse_command(command)`.
- **Execute** it with `controller.execute(rom)` (the `dmcomm.hardware.Controller` drives the toy).
- It **produces** `rom.result`, a string.

A DigiROM **succeeds** when all of these hold:

- the result contains `"r:"`
- `len(rom.result) >= 2 * len(rom)`
- for turn 1, the result contains no `" t"`

A result containing `"Error"` is flagged as interesting/failure.

**Why the length check:** `len(rom)` counts dmcomm's dash-separated command segments; each segment stores one sent + one received slot, so a complete run yields `2 * len(rom)` characters. A timeout aborts the run early and leaves the result short of that (a timed-out slot renders as `t`, which the turn-1 rule also catches).

Special non-DigiROM commands (an `OtherCommand`, where `signal_type is None`):

- `P` → pause (silent).
- `I` → return version info (TOML).
- anything else → error.

`process_new_digirom(command)` returns a tuple `(command_type, output)`:

| `command_type` | value | `output` |
|---|---|---|
| `COMMAND_DIGIROM` | 0 | a DigiROM object |
| `COMMAND_ERROR` | 1 | error string |
| `COMMAND_P` | 2 | `"[pause]"` |
| `COMMAND_I` | 3 | version info string |

### 4.2 Modes

A mode is the firmware's operating state — exactly one is active, and it decides what the device does all the way from boot until the user (or an error) switches it. Modes are how the firmware gets menu-driven interactivity *and* unattended operation out of a single `code.py`: software changes mode by writing sleep-memory and rebooting (`mode_change_reboot`), so every switch is a fresh boot.

The mode is stored in `alarm.sleep_memory` as `MAGIC + mode + requested_flag`. Per CircuitPython's docs, these contents are preserved across soft reboots, `microcontroller.reset()`, and watchdog resets — and lost only when power is removed or on brown-out. That durability is what lets a mode request survive the reboot it triggers. See [§5.2 modes](#52-modes) for the API and [§3.1 Control flow](#31-control-flow) for how boot picks the mode.

### 4.3 Transport

A *transport* is how command strings reach the firmware and how results get back to an app. The mode determines it — there is no negotiation:

- **WiFi / MQTT** — the primary app transport: the device subscribes to `wificom-input` and publishes to `wificom-output`. See [§5.3 mqtt](#53-mqtt).
- **Serial** — USB CDC, same command strings as an A-Com, for apps that don't support WiFi yet.
- **Punchbag** — standalone; no transport at all, DigiROMs come from `digiroms.txt` instead of an app.

### 4.4 Real-Time Battles

An RTB is the one case where two *devices* talk to each other, instead of an app asking one device a question. The app's only job is to start the battle (a `topic_action: "subscribe"` message); after that the two devices relay through one shared MQTT topic until both state machines finish — neither app is in the loop. Each side runs a `realtime.py` state machine: the host scans its toy first, then the two sides exchange DigiROMs so each toy "sees" the other. See [§5.4 realtime](#54-realtime) and the [§3.3 RTB flow](#33-real-time-battle-rtb-flow).

---

## 5. API reference

> All modules are imported as `wificom.<module>`. Signatures below are the public surface; private helpers (leading `_`) are omitted.

### 5.1 `main`

Orchestration, mode runners, and DigiROM execution.

**Entry & dispatch**

| Member | Signature | Notes |
|---|---|---|
| `main` | `main(leds)` | Entry point (called by `code.py`). Sets up Controller/Settings/UI/Status and dispatches to a mode. |
| `main_menu` | `main_menu(play_startup_sound=True)` | The menu: WiFi, Serial, Punchbag, Settings (plus a display-only Dev entry in Dev Mode — see **Gotchas**). |

**Mode runners**

| Member | Signature | Notes |
|---|---|---|
| `run_wifi` | `run_wifi()` | Connect WiFi+MQTT, run the WiFi loop, handle RTB. |
| `run_serial` | `run_serial(do_rainbow=False)` | USB serial loop. |
| `run_punchbag` | `run_punchbag()` | Standalone DigiROM tree menu. |
| `run_settings` | `run_settings()` | Settings menu: version, sound, delay, drive, UF2. |
| `run_drive` | `run_drive()` | Save settings, show the drive screen, hold C to reboot. |
| `run_unknown` | `run_unknown()` | Fallback runner for an unknown mode: first-run screen, then hold C to reboot. |

**DigiROM execution**

| Member | Signature | Notes |
|---|---|---|
| `execute_digirom` | `execute_digirom(rom, do_beep=True)` | Execute a DigiROM, report via `mqtt.handle_result` + `ui.digirom_result`. Returns the result string. |
| `execute_digirom_loop` | `execute_digirom_loop(rom, is_wifi)` | Turn-1 button delay, execute, and (if `is_wifi`) send output over MQTT. |
| `process_new_digirom` | `process_new_digirom(command)` | Parse a command → `(command_type, output)`. See [§4.1 DigiROM](#41-digirom). |

**Reboots, errors & plumbing**

| Member | Signature | Notes |
|---|---|---|
| `mode_change_reboot` | `mode_change_reboot(mode)` | Set a mode as *requested* and reboot into it via `microcontroller.reset()` (not `supervisor.reload()` — see [§4.2 Modes](#42-modes)). |
| `reboot_uf2` | `reboot_uf2()` | Reboot into the UF2 bootloader. |
| `failure_alert` | `failure_alert(message, hard_reset=False, reconnect=False)` | Show a failure screen and wait for a button (see **Gotchas**). |
| `report_crash` | `report_crash(crash_exception, connection_lost=False)` | Log the traceback to `wificom_log.txt` (rotating first), then `failure_alert`. |
| `hold_c_to_reboot` | `hold_c_to_reboot()` | Hold C for 2s → reboot to menu (used by drive/unknown modes). |
| `serial_readline` | `serial_readline()` | Read one USB serial line (accepts CR or LF); returns a stripped string or `None`. |
| `setup_battery_monitor` | `setup_battery_monitor()` | Build `status.BatteryMonitor` from `board_config.battery_monitor`, or `None` if unconfigured. |
| `rotate_log` | `rotate_log()` | Roll `wificom_log.txt` → `wificom_log_old.txt` when over `LOG_MAX_SIZE`. |

**Settings-menu helpers**

| Member | Signature | Notes |
|---|---|---|
| `menu_drive` | `menu_drive()` | Settings-menu "Drive" entry: `mode_change_reboot(MODE_DRIVE)`. |
| `display_info` | `display_info()` | Settings-menu "Version Info": show `version.onscreen()` until C. |
| `toggle_sound` | `toggle_sound()` | Settings-menu sound toggle (updates `settings.sound_on` and `ui.sound_on`). |
| `pick_delay` | `pick_delay()` | Settings-menu turn-1 delay picker. |
| `save_settings` | `save_settings()` | Save when exiting the settings menu (see **Gotchas**). |

**RTB**

| Member | Signature | Notes |
|---|---|---|
| `rtb_send_callback` · `rtb_receive_callback` · `rtb_status_callback` | `(message)` · `()` · `(status, changed, help_text=None)` | The callbacks passed to every `RealTime` runner — see [§5.4 realtime](#54-realtime). |
| `rtb_types` | `{(battle_type, user_type): RealTime class}` | RTB registry consulted by `run_wifi`; see [§7.3](#73-add-a-new-real-time-battle-type). |

**Gotchas** (behavior too detailed for the table):

- `main_menu`'s `* Dev Mode *` entry is display-only: its result is `None`, and `ui.menu` refuses to activate `None` results.
- `run_settings` in Dev Mode replaces Drive/UF2 with disabled `(Dev Mode no drive)` / `(Dev Mode no UF2)` entries.
- `run_drive` doesn't itself make CIRCUITPY writable — `boot.py` does that when the Drive mode is selected.
- `failure_alert`: A always continues (hard-reset or soft-reload per `hard_reset`); B reconnects only when `reconnect=True`, which Dev Mode forces off; without a screen, C acts as A.
- `save_settings`' on-screen "Can't save settings" warning appears only when `save()` returned `True` *and* set `settings.error`; if nothing changed, problems stay console-only.

Module globals set by `main()`: `controller` (dmcomm `Controller`), `settings`, `ui`, `status_display`, `startup_mode`. Also `done_wifi_before` (WiFi reconnect flag).

Constants: `COMMAND_DIGIROM=0`, `COMMAND_ERROR=1`, `COMMAND_P=2`, `COMMAND_I=3`; filenames `digiroms.txt`, `config.json`, `wificom_log.txt`, `wificom_log_old.txt`; `LOG_MAX_SIZE=2000`.

### 5.2 `modes`

| Member | Signature | Notes |
|---|---|---|
| `MODE_MENU` · `MODE_WIFI` · `MODE_SERIAL` · `MODE_PUNCHBAG` · `MODE_SETTINGS` · `MODE_DRIVE` · `MODE_DEV` · `MODE_UNKNOWN` | — | Mode constants: `"m"` `"w"` `"s"` `"p"` `"~"` `"d"` `"*"` `"?"`. |
| `get_mode` | `get_mode()` | Current mode, defaulting to `MODE_UNKNOWN`. |
| `get_mode_str` | `get_mode_str()` | The 2-char `mode+requested` data, or `"!!"` if the magic doesn't match. |
| `was_requested` | `was_requested()` | `True` if the request flag is set. |
| `set_mode` | `set_mode(mode, requested=True)` | Write a new mode to `alarm.sleep_memory`. Raises `ValueError` for an unknown mode. |
| `clear_request` | `clear_request()` | Clear the request flag (keep the mode). |

### 5.3 `mqtt`

MQTT connection, topics, callbacks, and RTB state.

**Topic scheme** (built from secrets; the username is lowercased):

```
<mqtt_username>/f/<user_uuid>-<device_uuid>/wificom-input     # app → device
<mqtt_username>/f/<user_uuid>-<device_uuid>/wificom-output    # device → app
```

| Member | Signature | Notes |
|---|---|---|
| `connect_to_mqtt` | `connect_to_mqtt(mqtt_client)` | Wire callbacks, connect, subscribe to `wificom-input`. Returns `True`/`False`. |
| `loop` | `loop()` | Pump the MQTT client. Call regularly. |
| `get_subscribed_output` | `get_subscribed_output(clear_rom=True)` | Return the pending DigiROM string (or `None`); clears it unless `clear_rom=False`. |
| `send_digirom_output` | `send_digirom_output(output)` | Publish the result to `wificom-output`. `output=None` is the keep-alive ping — stringified by `str()`, so it goes out as the JSON string `"None"`, not `null`. |
| `send_rtb_digirom_output` | `send_rtb_digirom_output(output)` | Publish an RTB result to the RTB topic. **Outputs of 8 characters or fewer are silently dropped** — the code's comment calls that length the "loaded digirom" (a marker rather than a result worth relaying). |
| `handle_result` | `handle_result(result)` | Log/handle a DigiROM result per `api_response`. |
| `quit_rtb` | `quit_rtb()` | Unsubscribe from the RTB topic and reset RTB state. |
| `rtb` | `RTB_data` | Live RTB state: `user_type`, `active`, `host`, `battle_type`, `invite_code`, `topic`, `digirom`. |

`MQTT_data` / module `_data` hold the connection state: `mqtt_client`, `last_application_id`, `is_output_hidden`, `api_response`, `new_digirom`, `cached_digirom_output` (the pre-built output message). Not part of the app-facing API — listed here so the names aren't a mystery.

**Input message** (app → device, JSON on `wificom-input`). A message is *either* a normal command *or* an RTB subscribe — not both.

Normal command:

```json
{
  "digirom": "V1-FC03-FD02",
  "application_id": 123,
  "api_response": false,
  "ack_id": 111111
}
```

`digirom` is required but may be `null`; `application_id` is echoed back as `application_uuid`. `ack_id` is optional and triggers an acknowledgement reply.

RTB subscribe:

```json
{
  "api_response": false,
  "topic_action": "subscribe",
  "topic": "RTB_TOPIC",
  "user_type": "guest",
  "host": "BrassBolt",
  "battle_type": "legendz",
  "invite_code": "1234"
}
```

`topic_action` + `topic` + `user_type` + `host` + `battle_type` + `invite_code` start the RTB (`digirom` / `application_id` are not read for a subscribe).

> ⚠️ **`api_response` is required in every message.** `on_app_feed_callback` reads it *before* dispatching on `topic_action`, so even an RTB subscribe without it raises `KeyError` and trips `report_crash`.

**Output message** (device → app, JSON on `wificom-output`). It is the version dictionary (see [§5.11 version](#511-version)) augmented with `device_uuid`, `application_uuid`, and `output`:

```json
{
  "name": "wificom",
  "version": "...",
  "circuitpython_version": "...",
  "circuitpython_board_id": "raspberry_pi_pico_w",
  "has_display": true,
  "turn_1_button": false,
  "device_uuid": "...",
  "application_uuid": 123,
  "output": "r:..."
}
```

An acknowledgement (when an incoming message carried `ack_id`) is a smaller message: `{ "application_uuid", "device_uuid", "ack_id" }`.

Note the dict is built **once** at MQTT connect (`connect_to_mqtt` caches `version.dictionary()` + `device_uuid`) and then mutated in place per send (`application_uuid`, `output`) — fields such as `has_display` / `turn_1_button` reflect *connect-time* state, not send-time.

**RTB topic** — while an RTB is active, messages are exchanged on `<host>/f/<topic>` (where `host` and `topic` come from the subscribe message).

### 5.4 `realtime`

Real-time battle state machines.

Constants: `STATUS_IDLE=0`, `STATUS_WAIT=1`, `STATUS_PUSH=2`.

**Callback interface** — every `RealTime` is constructed with four callbacks:

```python
RealTime(execute_callback, send_callback, receive_callback, status_callback)
```

- `execute_callback(digirom, do_beep)` — run a DigiROM on the local toy.
- `send_callback(message)` — send a message to the partner (over MQTT).
- `receive_callback()` — return a pending message from the partner, or `None`.
- `status_callback(status, changed, help_text=None)` — update the on-screen status.

**Class hierarchy:**

| Class | Role | Subclass must implement |
|---|---|---|
| `RealTime` | Abstract base class — it has no `loop()`; the state machine is advanced by the `loop()` methods on the Host/Guest subclasses. | `message()`, `matched(rom_str)` |
| `RealTimeHost(RealTime)` | Host: scans own toy, waits for partner, second comm. | `scan_str`<br>`scan_successful()`<br>`wait_min`<br>`wait_max`<br>`max_attempts`<br>`retry_delay`<br>`comm_successful()` |
| `RealTimeGuest(RealTime)` | Guest: waits for host, executes, replies. | `comm_successful()` |
| `RealTimeGuestTalis(RealTimeHost)` | Legendz guest (near-symmetric, uses the host interface). | — |
| `RealTimeHostTalis(RealTimeGuestTalis)` | Legendz host. | — |
| `RealTimeHostPenXBattle(RealTimeHost)` | Digimon Pen X host. | — |
| `RealTimeGuestPenXBattle(RealTimeGuest)` | Digimon Pen X guest. | — |

Key methods on `RealTime`: `execute(digirom, do_beep)`, `send_message()`, `receive_message()`, `receive_digirom()`, `update_status(status)`, `modify_received_digirom()`. Call `loop()` repeatedly to advance the state machine.

Class attributes `help_idle` / `help_wait` / `help_push` are the default help texts handed to `status_callback` by `update_status()`; subclasses override them as needed (e.g. `RealTimeGuestTalis.help_push = "Push button together"`). Partner messages stored by `receive_message()` expire after `_MESSAGE_EXPIRY_TIME = 30` seconds.

### 5.5 `ui`

`UserInterface` — screen, buttons, speaker, LEDs.

```python
UserInterface(display_scl, display_sda, button_a, button_b, button_c, speaker, leds, settings)
```

| Member | Notes |
|---|---|
| `has_display` (property) | True if the SSD1306 was found. |
| `display_error` | Set by the constructor: `None` on success, `"UI pins not set"` if pins are missing, or the exception raised during display init. Logged by `main()` when no screen is found. |
| `sound_on` (property) | Speaker on/off. |
| `display_rows(rows, y_start=None)` | Draw lines of text. |
| `display_text(text, y_start=None)` | Draw text (lines split on `\n`). |
| `clear()` | Clear the screen. |
| `is_a_pressed` / `is_b_pressed` / `is_c_pressed` / `is_any_pressed` | `(do_no_display=False)` button state. |
| `beep_normal` / `beep_activate` / `beep_error` / `beep_cancel` / `beep_ready` / `beep_failure` | Sound cues. |
| `new_digirom(rom=None, alert=True)` | LED/beep for an incoming DigiROM (color by turn). |
| `digirom_result(do_beep, interesting, success)` | LED/beep for a result. |
| `rainbow(extra_exit=lambda: False)` | Neopixel rainbow until a button / `extra_exit()`. |
| `menu(options, results, cancel_result)` | On-screen menu; A=move, B=activate, C=cancel. Returns the chosen `result`. Per its docstring, **only call it when a screen is present**; an entry whose `result` is `None` can't be activated (error beep — see `main_menu`). |

Screen: SSD1306, 128×64, I²C address `0x3c`. Color constants:

| Constant | Color |
|---|---|
| `COLOR_AT_WORK` | white |
| `COLOR_PAUSED` | orange |
| `COLOR_WAIT` | greenish blue |
| `COLOR_COM_BUTTON` | purple |
| `COLOR_VPET_BUTTON` | yellow |
| `COLOR_SUCCESS` | green |
| `COLOR_ERROR` | red |

### 5.6 `settings`

`Settings(filepath)` — persistent user settings in [§6.5 config.json](#65-configjson).

| Member | Notes |
|---|---|
| `sound_on` (property) | Speaker on/off. |
| `turn_1_delay` (property) | Seconds before a turn-1 DigiROM runs; **negative = wait for button press**. |
| `turn_1_button` (property, read-only) | True if `turn_1_delay < 0`. |
| `turn_1_delay_options()` | Menu list (current value first). |
| `initial_delay(turn, on_serial)` | Delay before first execution of a new DigiROM. |
| `neopixel_brightness(bright)` | `(bright: bool)` → bright or dim neopixel level. |
| `save(error_default=None)` | Write back if changed. Returns `False` if nothing changed; `True` if it wrote, declined to write, or the write itself failed with `OSError` — `True` never guarantees success, so check `error` (e.g. `"Not overwriting bad file"`, `"Can't save settings: ..."`). |
| `tenths(value)` | Module function: convert a float to integer tenths (used to compare delays regardless of float noise). |
| `error` | `str` or `None`. |

### 5.7 `status`

| Class | Notes |
|---|---|
| `StatusDisplay(ui, settings, battery_monitor)` | On-screen status for WiFi/Serial/Punchbag. |
| `StatusDisplay.change(mode, desc, instruction, status, show_battery=True)` | Set the four status lines, then redraw. |
| `StatusDisplay.do(status)` | Set the status line (DigiROM or string), clear the RTB help line, and redraw. |
| `StatusDisplay.rtb_help(message)` | Set an RTB help line. |
| `StatusDisplay.redraw()` | Redraw the status block. |
| `BatteryMonitor(pin, empty, full, charging)` | ADC battery gauge. |
| `BatteryMonitor.ratio()` | 0–1 fullness, or `None` if charging. |
| `BatteryMonitor.meter()` | Text meter like `[===  ]`, or `(On USB)`. |

### 5.8 `led_hardware`

`LedHardware(board_config)` — PWM LED + neopixel.

| Member | Notes |
|---|---|
| `add_settings(settings)` | Register settings (required before `bright`/`dim`). |
| `bright(color=None)` / `dim(color=None)` / `off(color=None)` | LED brightness states. |
| `change_color(color=None, brightness=None)` | Set neopixel color/brightness. |
| `fast_blink()` | Fast PWM blink. |
| `color` (property) | Current neopixel color. |

### 5.9 `sound`

`PIOSound(pin)` — RP2040 PIO speaker.

| Member | Notes |
|---|---|
| `play(notes)` | `[(frequency, duration), ...]`; `frequency=0` = silence. Background. |
| `play_one(frequency, duration)` | Play a single note. |
| `deinit()` | Release the PIO state machine. |
| `sound_on` | Mute switch. |

### 5.10 `punchbag`

Parses the tab-indented `digiroms.txt` tree.

| Member | Notes |
|---|---|
| `DigiROM_Tree(file_obj)` | Parse an open file object. |
| `.children()` | `[DigiROM_Node]` at the current level. |
| `.digirom(node)` | The DigiROM string at a leaf node, or `None`. |
| `.pick(node)` | Descend into a menu node. |
| `.back()` | Step up one level. |
| `.depth()` | Current depth. |
| `DigiROM_Node(text, pos)` | A node (`.text`, internal `.pos`/`.leaf_pos`). |
| `count_tabs(line)` | Module function: leading-tab count. Returns `NO_CONTENT` (`-1`) for comments/blank/tabs-only lines, `LEADING_SPACE` (`-2`) if a space precedes the text. |

The file format is a **tab-indented tree**: a line with no deeper-indented child is a menu entry; a more-indented line is a DigiROM leaf. `#` starts a comment (own line); blank lines are ignored; **tabs only** (a leading space is an error). See [§6.3 digiroms.txt](#63-digiromstxt).

### 5.11 `version`

| Member | Notes |
|---|---|
| `set_display(value)` / `set_settings(obj)` | Link display flag + settings (called by `main`). |
| `dictionary()` | Version info as an `OrderedDict`. |
| `toml()` | Version info as a TOML string (the `I` command response). |
| `onscreen()` | Short version string for the screen. |

`version_info.py` holds `name`, `version`, `variant`. Build CI **appends** new `version` / `variant` assignments (later assignment wins in Python); `name` is left as committed.

### 5.12 `import_secrets`

Loads `secrets.json` at import time and exposes module-level variables:

- `secrets_wireless_networks`, `secrets_user_uuid`, `secrets_device_uuid`, `secrets_mqtt_broker`, `secrets_mqtt_username`, `secrets_mqtt_password` — values from the file (empty string until loaded).
- `secrets_imported` — `True` once the file parsed cleanly.
- `secrets_error`, `secrets_error_display` — failure messages for console / screen; empty string when everything is fine.

See [§6.2 secrets.json](#62-secretsjson).

### 5.13 WiFi backends

`board_config.WifiCls` is chosen by `wifi_type`:

- `wifi_picow.Wifi` — Pico W. `Wifi().connect()` scans the configured networks, connects, and returns an `adafruit_minimqtt` client (SSL, `keep_alive=15`). Returns `None` on failure.
- `wifi_nina.Wifi` — currently a stub (`Wifi = None`); kept so `board_config` doesn't break.

---

## 6. Configuration files

### 6.1 `board_config.py`

Per-board pin map. Add a board by adding an `elif board.board_id == "..."` block that defines:

| Variable | Required | Notes |
|---|---|---|
| `wifi_type` | conditional — WiFi | `"picow"`, `"nina"`, or `None` (serial-only). |
| `led_pin` | always | PWM LED pin (or `None`). |
| `controller_pins` | always | List of `dmcomm.hardware` pin objects: `ProngOutput`, `ProngInput`, `InfraredOutput`, `InfraredInputModulated`, `InfraredInputRaw`, `TalisInputOutput`. |
| `extra_power_pins` | always | `[(pin, value), ...]` digital outputs. |
| `wifi_pins` | conditional — nina | ESP32 SPI pins (ignored on Pico W). |
| `ui_pins` | always | `display_scl`, `display_sda`, `button_a`, `button_b`, `button_c`, `speaker` (any may be `None`). |
| `neopixel` | optional | `{"pin", "n", "pixel_order"}`. |
| `battery_monitor` | optional | `{"pin", "empty", "full", "charging"}` (ADC counts). |

At the bottom, `WifiCls` is set from `wifi_type`. `picow_voltage_monitor(voltage)` converts a volt value to an ADC count for the Pico W.

**Serial-only caveat:** `main()` nulls `ui_pins["display_scl"]` whenever `WifiCls is None`, so a board with `wifi_type = None` runs without a display (straight to serial mode).

### 6.2 `secrets.json`

Template in `secrets.example.json`:

```json
{
  "wireless_networks": [
    {"ssid": "SSID1", "password": "Password1"},
    {"ssid": "SSID2", "password": "Password2"}
  ],
  "broker": "mqtt.wificom.dev",
  "mqtt_username": "WificomWebsiteUsername",
  "mqtt_password": "WificomWebsiteMqttAuthToken",
  "user_uuid": "WificomWebsiteUserUUID",
  "device_uuid": "WificomWebsiteDeviceUUID"
}
```

`wireless_networks` is tried in order. The UUIDs/credentials come from the wificom.dev web app. A missing/invalid file sets `secrets_imported=False` and a `secrets_error*` message (shown on boot in WiFi mode).

### 6.3 `digiroms.txt`

The Punchbag menu. Tab-indented tree (see [§5.10 punchbag](#510-punchbag)). Example:

```
Classic Punchbags
	DMOG you win
		V1-FC03-FD02
	DMOG you lose
		V1-FC03-FE01
Infrared
	D-Scanner
		Cure Box barcode
			BC1-0200000002711
```

### 6.4 `sources.json`

Build inputs for the CI that assembles the CircuitPython image:

```json
{
  "boards": {},
  "builds": {
    "default": {
      "circuitpython": "9.2.8",
      "dmcomm_python": "https://github.com/dmcomm/dmcomm-python/archive/refs/tags/v0.9.1.zip",
      "adafruit_bundle": "https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases/download/20250409/adafruit-circuitpython-bundle-9.x-mpy-20250409.zip"
    }
  }
}
```

### 6.5 `config.json`

The one file the firmware writes at runtime: persistent user settings, managed by [§5.6 settings](#56-settings). Created with defaults if missing; defaults from `Settings.__init__`:

```json
{
  "sound_on": true,
  "turn_1_delay": 3,
  "turn_1_delay_options": [0, 3, 5, -1],
  "neopixel_bright": 20,
  "neopixel_dim": 5
}
```

Written by `Settings.save()` (typically when leaving the settings menu) and auto-rewritten at load time if new keys were added. If the existing file can't be read, it is never overwritten — `settings.error` becomes `"Not overwriting bad file"`. `turn_1_delay` is in seconds (negative = wait for button press); neopixel values are brightness levels (`bright` 0–100, `dim` 0–50).

---

## 7. Recipes

### 7.1 Add a new mode

1. `modes.py`: add a constant (e.g. `MODE_FOO = "f"`) and add the char to `_MODES`.
2. `main.py`: write `run_foo()`, add it to the `branches` dict, and (if user-selectable) add it to the `main_menu` options/results.
3. (Optional) `boot.py`: handle any boot-time special case.

The mode lives in `alarm.sleep_memory` — [§4.2 Modes](#42-modes) explains what survives which kind of reset, which matters if boot-time selection is involved (step 3).

### 7.2 Add a new board

Add an `elif board.board_id == "<id>":` block in `board_config.py` defining the variables in [§6.1 board_config.py](#61-board_configpy). Set `wifi_type` to `"picow"` (Pico W), `"nina"`, or `None`.

### 7.3 Add a new real-time battle type

1. `realtime.py`: subclass `RealTimeHost` and/or `RealTimeGuest`, implementing the interface methods (`scan_str`, `scan_successful`, `message`, `matched`, `comm_successful`, and the timing properties).
2. `main.py`: register it in the `rtb_types` dict keyed by `(battle_type, user_type)`, e.g. `("mytoy", "host"): rt.RealTimeHostMyToy`.
3. The app sends `battle_type: "mytoy"` in the RTB subscribe message.

### 7.4 Build an app against the MQTT API

1. Connect to the broker (`mqtt.wificom.dev`) with your `mqtt_username` / `mqtt_password` (SSL).
2. Subscribe to `<username>/f/<user_uuid>-<device_uuid>/wificom-output` to receive results.
3. Publish a JSON command to `.../wificom-input` (see the **Input message** format in [§5.3 mqtt](#53-mqtt)).
4. For RTB, publish a `topic_action: "subscribe"` message with `topic`, `user_type`, `host`, `battle_type`, `invite_code`, then exchange on the shared RTB topic.
5. While idle the device publishes a keep-alive every ~5s; during an RTB it heartbeats `"RTB"` on `wificom-output` every ~10s.
6. The keep-alive payload has a quirk — see [§5.3 mqtt](#53-mqtt): a `None` ping is published as the string `"None"`, not `null`.
7. If you send your own keep-alive, make it a valid input message: it must still carry `digirom` (may be `null`), `application_id` and `api_response`.

---

## 8. Building, linting & testing

**Tests** (pytest, Python 3.11) — currently cover the `punchbag` parser:

```bash
pip install pytest==8.3.3
cd tests
python -m pytest
```

`tests/target_paths.py` puts `lib/` on `sys.path`; fixtures read from `tests/punchbag_data/`.

**Lint** (pylint, Python 3.10) — runs over all tracked `.py` files:

```bash
pip install pylint==2.17.1
pylint $(git ls-files '*.py')
```

Config in `.pylintrc`.

**CircuitPython build** — the `merge-libs-compile-circuitpython-files.yml` workflow merges `lib/` with the pinned CircuitPython + Adafruit bundle + dmcomm-python (from `sources.json`) and compiles the `.py` to `.mpy`. It also appends `version` (from `git describe`) and `variant` assignments to `version_info.py`, overriding the committed values; `name` is untouched.

---

*Generated from the `main` branch. If a signature here disagrees with the code, the code wins — please fix this doc.*
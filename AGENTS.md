# AGENTS.md

CircuitPython firmware for Raspberry Pi Pico W (RP2040): bridges physical toys (Digimon V-Pets, D-Scanner, Legendz) to apps over the wificom.dev MQTT cloud. `DEVELOPER.md` is the full developer reference (architecture, MQTT protocol, API) — read it before non-trivial changes.

## Commands

- Tests — run from `tests/`, **not** the repo root (see Gotchas):
  `cd tests && python -m pytest` (single test: `python -m pytest test_punchbag.py::test_ic`)
- Lint — run from the repo root: `pylint $(git ls-files '*.py')`; must stay at 10.00/10 (`fail-under=10`)
- CI pins: `pytest==8.3.3` (Python 3.11), `pylint==2.17.1` (Python 3.10). No type checker, formatter, or pre-commit.
- No local build: firmware images are built only by the `merge-libs-compile-circuitpython-files.yml` workflow, which merges `lib/` with the CircuitPython 9.2.8 + dmcomm-python v0.9.1 + Adafruit bundle pinned in `sources.json` and compiles `.py` → `.mpy`.

## Conventions

- **Indent with tabs, not spaces** (`.pylintrc` `indent-string='\t'`). Max line length 100.
- `useless-suppression` is enabled — don't add `# pylint: disable=` comments that aren't needed.
- `import-error` / `no-member` are disabled in `.pylintrc` because CircuitPython/dmcomm/Adafruit deps aren't installed locally — don't "fix" those imports.

## Gotchas

- The firmware can't run on a host: it imports CircuitPython-only modules (`board`, `alarm`, `microcontroller`, `displayio`, `rp2pio`, …). The only host-testable module is `lib/wificom/punchbag.py`; the `tests/` suite covers only that.
- Don't run Python/pytest from the repo root: `code.py` (firmware entry) shadows the stdlib `code` module, and `tests/target_paths.py` resolves paths relative to cwd.
- `lib/` contains only `wificom/`. `dmcomm` and `adafruit_*` libs are not committed — CI copies them in at build time. Don't commit them.
- `version_info.py` is CI-managed: the build appends `version` (from `git describe`) and `variant` assignments (later assignment wins). Don't hand-edit versions.
- `digiroms.txt` is a tab-indented tree: a leading space is a parse error; `#` comments go on their own line.
- `secrets.json` (device credentials; template in `secrets.example.json`) is **not** in `.gitignore` (only `secrets.py` is) — never commit it.
- Entry flow: `boot.py` (mode select, CIRCUITPY read-only) → `code.py` → `wificom.main.main(leds)`.

## Boards & releases

- `board_config.py` supports: `raspberry_pi_pico_w` (WiFi), `raspberry_pi_pico` and `seeeduino_xiao_rp2040` (serial-only), `arduino_nano_rp2040_connect` (nina — `wifi_nina.Wifi` is a `None` stub).
- CHANGELOG follows Keep a Changelog + SemVer; changelog notes go in the PR description. Publishing a GitHub release triggers the build workflow to attach the firmware zip (pushes also upload to S3).
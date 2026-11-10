# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Home Assistant Custom Integration** for Krüger Secomat dehumidifiers. The integration communicates with Secomat devices through the Krüger Cloud API at `seco.krueger.ch:8080`.

**Authentication**: Uses a `claim-token` header, read from the device via Bluetooth (`read_token.py`) or intercepted from the official app traffic with mitmproxy.

**Architecture**: Cloud polling integration (IoT class: `cloud_polling`) with a 60-second update interval. Do not go below 60 seconds: the cloud is not meant to be polled more often (issue #2).

## Core Architecture

### Component Flow
1. **Config Flow** (`config_flow.py`) → Validates claim token and sets up entry
2. **Integration Setup** (`__init__.py`) → Creates API client and coordinator
3. **Coordinator** (`coordinator.py`) → Manages polling and data updates
4. **Platform Entities** (`sensor.py`, `binary_sensor.py`, `switch.py`, `select.py`, `button.py`) → Expose device state to HA

### Key Components

**API Client** (`api.py`):
- `SecomatAPI` class handles all HTTP communication with Krüger Cloud
- Uses Home Assistant's shared aiohttp session (`async_get_clientsession`), passed in by the caller
- All methods are async and use 10-second timeouts
- Custom exceptions: `SecomatAPIError` for all API failures, `SecomatAuthError` (subclass), raised by `get_state` on 401/403

**Coordinator** (`coordinator.py`):
- `SecomatCoordinator` extends `DataUpdateCoordinator`
- Polls `api.get_state()` every 60 seconds (configurable in `const.py`)
- Returns dict with device state (temperature, humidity, mode, etc.)
- Converts `SecomatAPIError` to `UpdateFailed` for HA error handling

**Platforms**:
- **Sensors**: Temperature, Humidity, State, Operating Mode, Firmware, Target Moisture, Error Count, Next Start, Device Tick
- **Binary Sensors**: Eye Detects Object, Display Backlight, Problem
- **Switches**: Laundry Drying, Room Drying, Moisture Lock, Display Backlight
- **Select**: Target Moisture
- **Button**: Start Manual Drying, plus the entity service `secomat.start_drying` (`delay_seconds`)

All entity classes inherit from `SecomatEntity` (`entity.py`, a `CoordinatorEntity`), which sets the unique ID and device info.

## API Commands

Available commands sent via `api.send_command(command, args)`:

| Command | Args | Description |
|---------|------|-------------|
| `OFF` | None | Turn off device |
| `PRG_WASH_AUTO` | None | Start laundry drying (auto) |
| `PRG_WASH_MANUAL_ON` | `{"prg_wash_starttime": <delay_seconds>}` | Start laundry drying (manual); value is seconds from now until start (0 = immediate). Verified on hardware. |
| `PRG_WASH_MANUAL_OFF` | None | Cancel a pending delayed manual start (verified on hardware, not used by the integration yet) |
| `PRG_WASH_TIMER` | None | Start laundry drying (timer, not used by the integration) |
| `PRG_ROOM_ON` | None | Enable room drying |
| `PRG_ROOM_OFF` | None | Disable room drying |
| `PARAMETER_CHANGE` | `{"residual_moisture_target": 0-3}` | Set target moisture level (credit: @ratsch) |
| `PARAMETER_CHANGE` | `{"lock_residual_moisture_target": 0\|1}` | Toggle the app's "For all drying processes" lock; does not block moisture changes (credit: @ratsch) |
| `PARAMETER_CHANGE` | `{"hmi_backlight": 0\|1}` | Display backlight, the app's "Control light on the device" (found by gmb2012, verified on hardware) |

**Claim token via Bluetooth** (`read_token.py`, verified 03.11.2026): in normal operation the secomat does not advertise. A short press on the WLAN button starts pairing mode (button lights up permanently, ends on its own after a while); the device then advertises as `SECOMAT-<serial>` without a service UUID, so the script matches the name. It reads the token from GATT characteristic `bbbbbbbb-1234-5678-abcd-06050403ff01` (found by gmb2012). The token read matched the one in use, the press did not change it, and the cloud connection kept working. Range matters: an ESPHome proxy in another room saw the device, the Mac only right next to it. Running bleak from Claude's own shell aborts (no macOS Bluetooth permission); run it in Terminal.app.

## State Mappings

Defined in `const.py`:

**Secomat States** (`secomat_state`, phases explained by @KMaen, see `docs/API.md`):
- 0=ready, 1-14=drying, 15=finished (laundry dry, waiting to be removed), 16=aborted, 19=error
- 17/18 are service modes that never appear via the cloud and stay unmapped

**Operating Modes** (`operating_mode`):
- 0=standby, 1=no_program, 2=laundry_program
- Observed live: 1 means the device is on without a laundry program (e.g. only room drying active, app shows "Ready"); drying with the laundry program always runs in mode 2. That is why the Laundry Drying switch only checks mode 2.

**Humidity Levels** (`target_humidity_level`):
- 0=very_dry, 1=dry, 2=medium, 3=moist

## Development Commands

### Testing the Integration
There are no automated tests. Verify against the real device with the standalone scripts (`test.py` reads the token from `.env` or `SECOMAT_TOKEN`, `watch.py` only from `SECOMAT_TOKEN` or the first argument):
```bash
python3 test.py       # current state
python3 test.py -i    # interactive command tester
SECOMAT_TOKEN=... python3 watch.py   # print state changes live
```

### Local Installation
```bash
# Copy to HA config directory
cp -r custom_components/secomat /path/to/homeassistant/config/custom_components/

# Restart Home Assistant
# Use HA UI or CLI depending on installation method
```

### Debugging
- Enable debug logging in HA `configuration.yaml`:
  ```yaml
  logger:
    default: info
    logs:
      custom_components.secomat: debug
  ```
- Check logs: `~/.homeassistant/home-assistant.log` or via HA UI

## Code Patterns

### Adding New API Commands
1. Add command constant to `const.py`
2. Add method to `SecomatAPI` class in `api.py`
3. Use in platform entity (sensor/switch/select)

### Adding New Entities
1. Create a class inheriting from `SecomatEntity` and the HA platform entity (e.g. `SensorEntity`)
2. Set `_key`; the unique ID becomes `f"{serial}_{_key}"`
3. Implement required properties (`native_value`, `is_on`, etc.)
4. Add to entity list in platform's `async_setup_entry()`

### Error Handling in Actions
- Entity actions (`async_turn_on`, `async_select_option`, `async_press`, services) catch `SecomatAPIError` and raise `HomeAssistantError`, so the UI and automations see the failure. Never only log it.

### Session Management
- `SecomatAPI` requires a session; always pass `async_get_clientsession(hass)`
- The shared session is owned by Home Assistant, so never close it

## API Response Format

GET request returns:
```json
{
  "type": "STATE",
  "payload": {
    "now": 13256016,
    "secomat_state": 6,
    "operating_mode": 2,
    "room_drying_enabled": 1,
    "ambient_temperature": 20.87,
    "humidity": 50.50,
    "next_start": 0,
    "target_humidity_level": 1,
    "target_humidity_level_locked": 1,
    "hmi_backlight": 0,
    "eye_seeing_object": 1,
    "error_list": [],
    "fw_version": "0.3.06",
    "serial_number": "43.16554"
  }
}
```

POST command returns:
```json
{
  "status": "OK"
}
```

Error responses (observed):
- Invalid claim token: HTTP 401 with JSON `{"error":401}`
- Empty claim token: HTTP 403 with an nginx HTML page

## Important Notes

- **No local device communication**: Device has no open ports, all communication goes through Krüger Cloud
- **Token security**: Claim token is stored unencrypted in the HA config entry (`.storage/core.config_entries`)
- **Entity naming**: Uses `has_entity_name = True` pattern (HA 2022.9+)
- **Unique ID format**: `{serial_number}_{entity_type}` prevents duplicate entities
- **Device info**: Defined once in `SecomatEntity`
- **Branding**: the device brand is written "secomat" (lowercase) in all user-visible text; class names and code identifiers stay `Secomat...`

## Releases & HACS

- **Release**: bump `version` in `manifest.json`, tag `vX.Y.Z`, create a GitHub Release with notes. HACS reads releases, a bare tag is not enough. Call out breaking changes in the notes.
- **Validation**: `.github/workflows/validate.yml` runs the HACS action and hassfest on every push and daily; keep it green.
- **HACS default store**: listed since 02.11.2026 via [hacs/default#12854](https://github.com/hacs/default/pull/12854). Users install it from the search, no custom repository needed. Since HA 2026.11 HACS is built into core as the Marketplace (Settings → Marketplace), which reads the same hacs/default catalog and `hacs.json`; standalone HACS only runs on 2026.10 and older.
- **Keep the listing**: never rename, transfer, archive or delete the repo, and never delete releases (users can pin older versions).
- **Manifest `categories`**: rejected by hassfest on stable HA 2026.10 (dev only). Re-add `["climate.air_purifiers_humidifiers", "appliances_cleaning.laundry"]` once a stable release accepts it; until then the HACS action warns about missing categories.

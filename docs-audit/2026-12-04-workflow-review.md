# 2026-12-04 workflow review

Code baseline: [AzurPilot d5e5e606](https://github.com/wess09/AzurPilot/tree/d5e5e606f9d072bfb8b22c205dee83243b4b2be9).

| Reader scenario | What was checked in the source | What the guide now answers |
| --- | --- | --- |
| Start with a fresh emulator | `frontend/src/pages/ConfigManager.tsx`, `frontend/src/pages/TaskConfig.tsx`, `frontend/src/components/MonitorPanel.tsx`, `config/template.json` | The real entry points; how to check ADB, a fresh task frame and an in-game result separately; why a template can run more than one task |
| Open WebUI without LAN exposure | `config/deploy.template.yaml`, `module/api/app.py`, `module/runtime/password_utils.py` | Loopback versus LAN/tunnel; exact password key; when a password file is generated |
| Import a config without overwriting | `module/api/config_service.py`, `module/runtime/fleet_database.py` | What the JSON contains; existing-name and leftover-ledger conflicts; when to use a full migration instead |
| Move to another computer | `module/base/backup.py`, `module/persistence/database.py`, `module/runtime/fleet_database.py` | How to read the backup manifest, retain the database and marker together, and preserve the fleet ledger separately |
| Enable Operation Siren | Existing task prerequisites and the monthly exploration entries | The recommended order no longer asks readers to test Daily before its prerequisites |

These checks are against repository code and configuration. They are not a device, game-recognition, or restore test.

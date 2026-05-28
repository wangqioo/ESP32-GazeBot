# ESP32 GazeBot

This is the top-level development workspace for ESP32 GazeBot. It keeps the
hardware/firmware and backend service repositories together while preserving
their independent Git histories.

## Repositories

| Path | Repository | Purpose |
| --- | --- | --- |
| `hardware/` | `wangqioo/open-deskbot-hardware` | ESP32-S3 main firmware, camera firmware, mechanical assets |
| `service/` | `wangqioo/open-deskbot-service` | ASR/LLM/TTS backend, camera vision service, debug UI |

## Clone

```bash
git clone --recurse-submodules https://github.com/wangqioo/ESP32-GazeBot.git
cd ESP32-GazeBot
```

If you cloned without submodules:

```bash
git submodule update --init --recursive
```

## Update All Repositories

```bash
git pull
git submodule update --remote --merge
```

## Development

Hardware firmware:

```bash
cd hardware
cp deskbot.local.env.example deskbot.local.env
cd deskbot-rom
./flash_rom.sh all
```

Camera firmware:

```bash
cd hardware
cd deskbot-camera
./flash_camera.sh all
```

Backend service:

```bash
cd service
./start.sh
```

## Notes

- Commit firmware/backend changes inside `hardware/` or `service/` first.
- Then commit the updated submodule pointer in this parent repository.
- Use this parent repository for workspace-level docs, scripts, and orchestration.

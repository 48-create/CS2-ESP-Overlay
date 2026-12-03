# CS2 ESP Overlay

A Windows desktop overlay for visualizing explicitly provided player telemetry in a private/test environment.

## Safety and data source

This project does not read CS2 process memory, inject DLLs, bypass anti-cheat, or extract hidden player positions. It only displays player rectangles and status values supplied by an external telemetry sender. Use only data you are authorized to access.

## Current project status

The planned application uses Python and PySide6, receives JSON telemetry over UDP (default port 49000), and can be tested with synthetic demo data. The overlay does not automatically obtain world-to-screen positions from CS2 Game State Integration; those positions must be supplied by an authorized source.

## Planned files

- `src/` — application, overlay, settings, and telemetry receiver
- `tools/send_demo.py` — synthetic telemetry sender
- `tests/` — telemetry validation tests
- `requirements.txt` — Python dependencies
- `build.bat` — Windows build helper

The application source and build scripts will be added in subsequent commits.
# WEBBOUND: THE CITY IS YOURS — Godot 4.8

Android ARM64 first-person traversal game foundation.

## Open
1. Install Godot 4.8 stable and matching export templates.
2. Open `project.godot`.
3. Run `scenes/main.tscn`.

## Controls
- WASD / left touch joystick: move
- Mouse / right touch area: look
- Space / Jump: jump (buffered + coyote time)
- Shift / Sprint: sprint
- Q / E: fire independent webs
- R: release both webs without resetting velocity
- Airborne jump near a wall/obstacle: context-sensitive wall jump, vault or climb impulse

## Current systems
- First-person CharacterBody3D movement with acceleration, air control, gravity, FOV feedback, jump buffering and coyote time.
- Dual independent web anchors with spring/damping swing forces and Verlet rope rendering.
- Context-sensitive wall-run, vault and wall-climb impulse controller.
- Multitouch joystick, look zone and action buttons.
- Procedural modular city district with road grid, building collision, instanced windows, rooftop parapets/HVAC, street lamps and trees.
- Deterministic day/night lighting cycle.
- Local ConfigFile save store.
- Android ARM64 export preset and GitHub Actions workflow.

## Important limitations
This remains a development build, not a finished commercial-quality game. It does not yet contain a production humanoid mesh/rig, real animation library, IK on a validated skeleton, polished first-person hands/legs, finished menu/pause/settings UI, weather, final audio assets, or verified Android APK. The city is generated modular geometry and still needs authored asset art. See `docs/IMPLEMENTATION_STATUS.md`.

## Assets and licensing
Candidate sources were researched and recorded in `ASSET_MANIFEST.csv`. No external asset is marked integrated until it has actually been downloaded, inspected, and imported. Poly Haven assets are CC0; Quaternius uses CC0 or QAL depending on the pack; Kenney asset pages identify CC0 licensing. Verify the exact pack's included license before shipping.

## Android build
See `docs/ANDROID_BUILD.md`. GitHub Actions must run successfully before claiming an APK exists.

# Virtual Xbox Controller for Android

Android controller bridge that reads supported physical game controllers and exposes a system-wide virtual gamepad through Android's Linux input stack.

This is **my development fork**, not the original repository. The original upstream project is [misakidebugged/Virtual-Xbox-Controller-Android](https://github.com/misakidebugged/Virtual-Xbox-Controller-Android); this repository is [IIIStillexIII/Virtual-Xbox-Controller-Android1](https://github.com/IIIStillexIII/Virtual-Xbox-Controller-Android1). The upstream project is kept as the reference/base, while changes are made in this fork.

## Project goal

The goal of this fork is to keep the original Virtual Xbox Controller app and its overall design as close to upstream as practical, while improving it into a reliable system-wide controller bridge for Android. A generic physical gamepad connected over USB or Bluetooth should be mapped to one of exactly two virtual controller profiles — **Xbox Series X|S** or **PlayStation 5 DualSense** — so Android and games that support those controller input paths can recognize and use it as a gamepad. The app must also retain **Desktop mode**, support a user-selectable **Root or Shizuku** injection backend, and provide complete practical mapping for buttons, sticks, triggers and D-pad.

### Original project remains the foundation

This fork must remain based on the original **Virtual Xbox Controller for Android** project by [misakidebugged](https://github.com/misakidebugged/Virtual-Xbox-Controller-Android). The original project's application structure, core architecture, established input and service flows, existing features, and visual design must remain the foundation of the project and be preserved wherever practical.

My changes are intended to improve and extend the original application, not replace it. Development should build on the upstream code and its working systems through focused, compatible improvements. The fork must not turn into a separately designed or unrelated implementation, rewrite functioning subsystems without a demonstrated technical need, or remove existing functionality just to add the new controller profiles. New mapping and compatibility capabilities should be integrated into the original project structure while retaining its behavior, design, and identity. Any necessary architectural changes should be limited to the smallest practical scope and preserve existing features, including Desktop mode.

### Development rule: improve the original, do not replace it

The original Virtual Xbox Controller is the project's foundation and must remain the application we are improving. Before implementing a feature or changing a subsystem, compare the upstream implementation with this fork and verify what already exists and how it currently works. Do not rebuild, duplicate, or replace functionality that the original project already provides unless a concrete defect or limitation has been identified.

Use other projects such as [GPad2Xbox](https://github.com/ZHStore19/GPad2Xbox) only as technical references for specific ideas where useful. They are not a replacement foundation, and their architecture or implementation must not be copied wholesale. Prefer small, targeted changes that integrate with the original Virtual Xbox Controller architecture and preserve its existing UI, Desktop mode, services, and working features.

Every change should have a clear reason, a narrowly defined scope, and a compatibility check against existing behavior. Preserve the two intended virtual gamepad profiles — Xbox Series X|S and PS5 DualSense — and do not introduce additional gamepad profiles unless the project goal is explicitly changed. The mandatory review and no-duplication policy is documented in [Development Rules](docs/DEVELOPMENT_RULES.md).

A key target for compatibility testing is **Call of Duty: Mobile (CODM)**, alongside other Android games with controller support. The objective is genuine system-level input-device recognition, **not** an on-screen overlay or touch-control/macro mapping. CODM compatibility is a target to verify on real devices; it is not claimed as guaranteed, and this project does not attempt to bypass a game's anti-cheat or controller restrictions.

This is a specialized fork of the original Virtual Xbox Controller project. The current fork focuses on two virtual gamepad profiles:

- **Xbox** — Xbox-style virtual controller profile.
- **DualSense** — PlayStation 5 DualSense-style virtual controller profile.

**Desktop mode** is a separate input mode for mouse/keyboard-style navigation. It is not a third virtual gamepad profile.

### CODM compatibility objective: make different physical gamepads usable

Call of Duty: Mobile does not accept every physical gamepad as a supported controller; compatibility is limited to controller families the game recognizes, such as Xbox and PlayStation controllers. The central purpose of this fork is to bridge that gap: take input from as many different physical USB and Bluetooth gamepads as the Android device can read, translate their controls into the selected Xbox Series X|S or PS5 DualSense profile, and expose that profile as a system-level virtual input device for the game.

In practical terms, the intended result is that a player can use a supported generic or third-party physical gamepad in CODM through the virtual Xbox or DualSense profile, even when CODM would not recognize that physical gamepad directly. This requires correct input translation and compatible virtual-device behavior — not merely changing the displayed device name or identifiers. The goal is to achieve this without touch overlays, touch injection, macros, or bypassing anti-cheat or game restrictions.

This is a development and real-device validation target, **not a claim that every controller or Android device already works**. Success must be checked with different physical controllers on actual Android devices and CODM versions. The virtual `uinput` device may not reproduce every hardware/protocol characteristic of a genuine Xbox or PlayStation controller, which can limit recognition.

## How it works

```
Physical controller (USB or Bluetooth, where supported)
                 |
                 v
        Android/Linux input events
                 |
                 v
       Controller mapping pipeline
                 |
                 v
       Virtual device via uinput
                 |
                 v
       Android system input stack
```

The app reads supported physical input devices and maps their buttons, sticks, triggers and D-pad to the selected virtual profile. The virtual device is created through Linux `uinput`.

### Important technical limitation

The Gamepad profiles are exposed through Linux `uhid` with HID report descriptors and profile-specific input reports: Xbox Series X|S uses the Bluetooth bus identity, while DualSense uses the USB HID identity. This is materially different from merely creating a generic `uinput` device and assigning it a name or VID/PID. Desktop mouse/keyboard sidecars continue to use VXCA's existing `uinput` path. Virtual HID recognition still depends on the Android kernel/input stack and the target app; CODM acceptance is not guaranteed until tested on-device.

In particular, virtual-controller operation does not guarantee that every game — including Call of Duty: Mobile — will accept the device. Compatibility must be verified on the target phone, Android build and game version.

## Input and injection

- **USB:** Steam Controller devices use the project's dedicated Steam USB path. Other supported USB controllers are read through evdev.
- **Bluetooth:** Supported paired Bluetooth gamepads can be selected through the app's Bluetooth transport.
- **Injection backend:** The user must be able to choose either **Root** or **Shizuku** in the existing Settings interface. Root and Shizuku use the existing VXCA backend/service paths to create the virtual HID device. Both `/dev/uhid` and the existing `/dev/uinput` sidecar path must be accessible for full Gamepad/Desktop functionality.
- **Explicit selection:** Use only the backend the user selected. If it is unavailable or unauthorized, show a clear status and recovery guidance; do not silently switch to the other backend.
- **Shared pipeline:** Backend selection changes only how the virtual input device is created/managed. Both backends must feed the same existing controller mapping and virtual-profile pipeline; do not fork or duplicate the mapping engine.
- **Shizuku compatibility fallback:** If Shizuku cannot create a `uinput` device, the app may retain its existing `injectInputEvent` fallback. The UI/logs must identify this as legacy event injection, not as a system virtual gamepad; games may filter it.
- **Permission and availability checks:** Check root availability or Shizuku connection/authorization before starting injection. Explain actionable recovery steps when access is missing.
- **Persistence and status:** Remember the selected backend across app restarts and show the selected/active backend and its readiness in the existing UI.
- **Hotplug and recovery:** The input pipeline monitors device changes and handles evdev synchronization loss.
- **Calibration:** Stick calibration and sensitivity controls are available in the app.
- **D-pad:** Standard buttons and supported evdev hat axes are mapped to the virtual D-pad.

USB device discovery and auto-launch behavior can vary by Android version and device. The manifest's USB attachment filter currently targets Valve's Steam Controller; generic USB HID devices may need the app to be open so its runtime USB discovery can handle them.

## Requirements

- Android device with USB host support for wired controllers, or Bluetooth support for wireless controllers.
- A supported physical controller.
- For Root backend: working root access and kernel support for the required input interfaces.
- For Shizuku backend: Shizuku installed, running and authorized.
- The availability of `/dev/uinput`, evdev device permissions, and related kernel features varies across Android devices. Root access alone does not guarantee that every backend will work.

## Setup

1. Install the app.
2. Connect or pair the physical controller.
3. Open the app and choose USB or Bluetooth transport.
4. In the existing Settings section, choose the injection backend: **Root** or **Shizuku**.
5. Check the backend readiness/status message. If Root or Shizuku is unavailable, follow the displayed recovery guidance or manually select the other backend.
6. Select the desired virtual profile: **Xbox** or **DualSense**. Use Desktop mode separately when mouse/keyboard navigation is desired.
7. Start the controller service and check the app's connection/status log.

## UI and product consistency

Backend selection belongs in the existing **Settings** area and must follow the original VXCA visual language and navigation. Do not create a duplicate settings screen, a separate backend-management app, or a second controller interface. Keep backend choice clearly separate from **Controller Mode** (Gamepad/Desktop) and from the virtual gamepad profile choice (Xbox Series X|S/DualSense).

The selected backend is an implementation/permission choice, not a controller profile and not a Controller Mode. It must not change the user's selected virtual controller profile or Desktop behavior. Preserve existing screens and add only the smallest controls, status indicators, and permission guidance needed.

## Development status

This project is under active development. CI builds verify that the Android project compiles, but CI does not test physical USB/Bluetooth controllers, root permissions, Shizuku injection on a real device, or compatibility with individual games.

Please include the Android version, device model, controller model, connection type and relevant app logs when reporting a hardware compatibility issue.

## Credits

This project is a fork of [misakidebugged/Virtual-Xbox-Controller-Android](https://github.com/misakidebugged/Virtual-Xbox-Controller-Android). See the source repository and in-project license files for the original project's licensing and attribution.

## Architecture and integration policy (current development)

The upstream VXCA implementation remains the source of truth for the application architecture. Keep its existing physical-input discovery, evdev readers, USB/Bluetooth handling, mapping, calibration, hotplug handling, Desktop mode, UI, backup/import/export, and service behavior. Before adding anything, inspect the upstream and fork implementations and improve an existing subsystem when possible. Do not create duplicate services, mapping engines, settings screens, profile systems, or backup functionality.

### Virtual-device backends: do not confuse uinput and UHID

- The upstream VXCA's existing `uinput` implementation is a Linux input-core virtual device. Preserve it as the established upstream behavior unless a specific tested limitation requires an alternative.
- `UHID` is a separate HID-device mechanism. It is being evaluated in this fork as an additional virtual-device backend because HID identity/report behavior may be relevant to controller recognition. UHID must not be described as already working or as guaranteed to make CODM recognize the controller.
- NeuroPad is a technical reference for HID report descriptors, UHID lifecycle/events, report formatting and output/rumble handling. Reuse only the exact components that are needed and validate them against the selected Xbox Series X|S and DualSense profiles. Do not import NeuroPad's application or physical-input engine.
- NexPad is a reference for selected low-level techniques such as device discovery, hotplug and input normalization only where VXCA does not already provide an equivalent. Do not transplant its engine or duplicate VXCA functionality.
- GamepadFusion may inform axis-identification and multi-device handling improvements, but its Xbox 360 virtual identity is not one of this project's target profiles. Do not introduce Xbox 360 support.
- GPad2Xbox is a separate research reference. Claims about CODM compatibility must be established from source analysis and real-device tests, not project descriptions or assumed identifiers.

### Target profiles and modes

The only virtual gamepad profiles are **Xbox Series X|S** and **PS5 DualSense**. Do not add Xbox 360, Xbox One, DualShock 4, or Switch profiles. **Desktop** is an existing Controller Mode, not a virtual gamepad profile. Root and Shizuku are selectable privilege/injection backends, not controller profiles and not automatic modes. Keep these choices separate in the existing UI.

### Security and reliability requirements

- Root IPC must authenticate/validate its caller and expose only narrowly scoped operations. Never provide an unrestricted shell-command interface over a local socket.
- Native reader startup must return and propagate actual errors; a daemon must not report success merely because a request was received.
- Check `/dev/uinput` and `/dev/uhid` independently and report the exact failing interface and operation. Root availability alone does not prove either device can be opened or used.
- Do not report a virtual controller as ready until creation succeeds and Android input-device registration is independently observed. Device names alone are not reliable identity checks.
- HID report descriptor lengths, report IDs, payload lengths, output reports and feature-report handling must agree exactly. Validate Xbox and DualSense separately with byte-level tests.
- Preserve existing USB/Bluetooth transports and mapping behavior. Identify physical devices using stable per-device attributes (including sysfs/phys where available), not VID/PID alone; handle composite USB interfaces without merging unrelated controllers.
- Preserve correct event recovery, including `SYN_DROPPED`, and validate axis ranges, inversion, trigger semantics and D-pad mapping.
- Do not claim Root, Shizuku, UHID, rumble, or CODM compatibility based only on a successful APK build.

### Branch and validation status

Root/Shizuku and UHID work is experimental and must be reviewed in its feature branches/PRs before merging. Open Draft PRs are not part of `main` until merged. A successful GitHub Actions build demonstrates compilation only; it does not demonstrate that Android registers the virtual device or that CODM accepts it.

Required validation is staged: (1) compile and static/unit tests; (2) create/destroy the virtual device through the selected backend; (3) confirm Android InputReader registration and inspect reported sources, axes and identity; (4) verify every button, stick, trigger and D-pad direction; (5) verify output/rumble where implemented; (6) test with real USB and Bluetooth controllers; (7) test actual recognition and gameplay in CODM. Record device model, Android version, kernel/root environment, backend, physical controller and logs for each hardware test.

The development rule is simple: **VXCA first; borrow only missing, proven pieces from other projects; never duplicate existing functionality.**

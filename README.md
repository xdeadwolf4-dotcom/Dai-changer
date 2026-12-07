# DPI Changer

Android project, independent of AI Gaming Lab.

## Goal
Select an installed app or game and configure its display density (DPI) independently, leaving the phone's original display density unchanged, including when entering or exiting the game.

## Acceptance criteria
- Select a supported installed game.
- Apply an actual per-app density override, not a simulated value.
- Verify that the selected app's effective density changes.
- Verify that the launcher and other apps retain their original density, even while the game is active.
- Provide a reset option and report unsupported devices explicitly.
- No game file modification, input automation, or anti-cheat bypass.

## Technical status
Feasibility investigation; no APK or DPI-changing implementation yet. The public Android SDK does not expose a general API for changing another application's density on the primary display. Display-wide density changes do not satisfy the isolation requirement. Android Game Mode interventions can configure per-game rendering resolution on supported devices, but this is not equivalent to independent DPI control. Device-specific native settings may be investigated where supported.

## References
- [Android device compatibility mode](https://developer.android.com/guide/practices/device-compatibility-mode)
- [Android Game Mode interventions](https://developer.android.com/games/optimize/adpf/gamemode/gamemode-interventions)
- [Android activity launch policy](https://source.android.com/docs/core/display/multi_display/activity-launch)

No global DPI changes are implemented or authorized by this specification.

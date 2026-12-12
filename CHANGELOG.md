# Changelog

## Unreleased

- At 0 % the fans go back to macOS, so macOS can stop idle fans.
  A manual target cannot go below the fan minimum.
- M1–M4: the helper waits up to 1 s for the SMC to confirm manual mode.
  Before, it read the mode too early and reported "Your Mac refused the command".
- `scripts/build.sh` signs with the certificate hash, because a name can match two certificates.
- Helper version 8: click "Allow fan control" once after the update.
- Lower idle cost. The app asks the helper for its state every 5 s while the popover is closed,
  and every 1 s while it is open. A closed popover does no layout work.
  The menu bar temperature updates every 5 s.
- The helper reads only the core, SSD and battery sensors, and finds them once.
  It asks the SMC for each key type once and reads fan targets again only after a write.

## 1.0.0 — 2026-11-27

First public release.

- Menu bar popover: core temperature, fan speed, on/off switch, draggable curve, profile.
- Presets Quiet, Balanced, Cool, Cold and Very Cold, plus your own profiles.
- Thermal inertia: the curve follows a smoothed temperature (Fast 10 s, Smooth 45 s,
  Very Smooth 90 s). Cooling is followed three times faster than heating.
- Fan level changes by at most +2 %/s and −3 %/s.
- Fail-safe: 100 % at an average of 95 °C or any core at 105 °C, until 90 °C / 100 °C.
- Fans go back to macOS when the app quits or crashes, the switch is off, or the SMC refuses a write.
- 15 languages.

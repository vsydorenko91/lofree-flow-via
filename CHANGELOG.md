# Changelog

## 0.6.0 — 2026-12-27

### Automatic USB layout selection (experimental)

Flow84 now recognizes common macOS and Windows USB connection patterns and selects the corresponding base and Fn layers. No companion app is required. The keyboard waits for keys to be released and macro playback to finish before changing layouts.

If detection misses, use the existing Windows or Mac mode key. A manual switch takes priority until USB reconnects. Unrecognized hosts keep the current layout. Bluetooth does not use this feature.

### Verification

One Flow84 running 0.6.0 detected macOS over USB and activated the Mac layout. The full profile from 0.4.0 was restored, saved and read back successfully. Windows detection was tested in the emulator only.

## 0.5.0 — 2026-12-08

- **Fn toggle in VIA.** Assign `TG(1)` for Windows or `TG(3)` for Mac. One press activates the Fn layer and a second press returns to typing. The assignment can be saved on the keyboard. Reconnecting the keyboard or switching OS modes clears the active toggle.
- **Fn + W/A/S/D now defaults to ↑/←/↓/→** on both Windows and Mac. Each arrow can still be remapped in VIA. Restoring a full profile from an earlier version restores that profile’s Fn assignments.

### Try it with Fn + Esc

In VIA’s Keymap tab, assign `TG(3)` to Esc on layer **3** for Mac, or `TG(1)` to Esc on layer **1** for Windows. Hold Fn, tap Esc, then release both keys. Use W/A/S/D as arrows. Tap Esc again to return to typing. Select **Flow84 → Save to keyboard** to keep the assignment.

Fn + Esc and WASD navigation were tested on one Flow84 over USB with the pre-release build. Emulator tests cover both OS layer pairs, held keys during a toggle, and saving and reloading a profile.

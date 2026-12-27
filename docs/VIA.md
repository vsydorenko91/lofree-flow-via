# VIA protocol coverage

Transport: unnumbered 32-byte Raw HID, usage page `0xff60`, usage `0x61`
(see [ARCHITECTURE.md](ARCHITECTURE.md)). `tools/via_proto.py` is a Python reference
model with the same behavior; `tests/test_protocol_native.py` compares it with the C code.

## Standard commands

Protocol version 13, keyboard values (uptime, layout options, firmware version), switch
matrix state query (physical rows, three bytes per row, most significant byte first),
dynamic keymap get/set for single keycodes and bulk buffers
(4 layers, matrix 6×22), keymap reset (`0x06`, RAM only), macro count/size/buffer (`0x0C..0x10`). Anything else (encoders, QMK lighting, bootloader jump) is answered
with the VIA "unhandled" byte `0xFF`.

Keycodes: basic usages `0x04..0xA4`, mod-tap `0x2000..0x3FFF`, layer-tap `0x4000..`
(Win base → layer 1, Mac base → layer 3), macros `0x7700..0x7707`, movable factory functions
`0x7E00..0x7E09`, and `KC_TRNS` (0x0001) on Fn layers 1 and 3. Transparent entries follow
the current base assignment for the same OS, including after a base remap or profile reload.
Unsupported assignments are rejected atomically.

## Using the tester and Fn assignments

In VIA’s Key Tester, enable **Test Matrix** and hold a switch to see its physical position.
Fn, disabled keys, and tap-hold keys appear at the switch you press.

To inherit a base assignment, select layer 1 (Windows Fn) or 3 (Mac Fn) in Keymap,
select the position, and choose **Basic → ▽ (Pass-through)**. In **Any**, enter
`KC_TRNS` or `0x1` without leading zeros.
The default Fn layers map W/A/S/D to Up/Left/Down/Right. A restored VIA profile
keeps its own assignments. To toggle Fn, assign `TG(1)` on Windows base layer 0
or `TG(3)` on Mac base layer 2 to a key of your choice. Assign **▽** or the
same toggle to that position on the matching Fn layer so another press turns
it off. Physical Fn still works while held. The toggle binding can be saved;
the active lock clears on reconnect, OS/transport switch, or keymap rebuild.

To relocate a Lofree action, assign its named custom keycode to the destination.
The original key keeps its action until you remap it. Use **Flow84 → Save to keyboard**
to keep either change after power-off.

## Custom values (menu in `definitions/flow84.json`)

Channel 0; command `0x07` sets, `0x08` gets, `0x09` is VIA's automatic "save" which
never writes flash.

| id | Meaning | Values |
|---|---|---|
| 1 | Save to keyboard (set only, value 1) | button |
| 2 | Status string (get) | "Saved", "Unsaved changes", "No saved profile", "Save failed" |
| 3 | Telemetry (get): save counters, stage, matrix pass counter | diagnostics |
| 6 | White key backlight | 0..4 |
| 10 | Side RGB color | 0..7 (red, green, yellow, turquoise, cyan, blue, purple, white) |
| 11 | Side RGB effect | 0 steady, 1 breathing, 2 off |
| 12 | Raw journal record (get) | slot 0..16, 28 bytes |
| 13 | "Unsaved changes" indicator | read-only toggle (clicks are acknowledged and ignored) |
| 14 | Tap-hold timeout preset | 0 normal, 1 short, 2 long, 3 very long |
| 15 | Firmware version (get) | minor version number; the full version is the VIA firmware-version keyboard value (`major<<16 \| minor<<8 \| patch`) |
| 18 | Tap-hold decision | 0 hold when another key is pressed, 1 when another key is pressed and released, 2 only after the timeout |
| 16 | Reset to factory (set only, value 1): factory keymap and empty macros in RAM; lighting and timeout are kept; press Save to make it permanent | button |

From 0.6.0, `python tools/device_check.py telemetry` shows the active layout
and detected USB host separately. In the 32-byte value 3 reply, offsets 19 and
20 encode these as 1 for Windows and 2 for Mac. Zero means unavailable or unknown.
A manual switch can make the two values differ. Byte 21 is the captured SETUP byte
count (255 when closed). Bytes 22–31 contain the low bytes of the first ten
captured lengths for diagnostics. Unused entries can contain earlier data.

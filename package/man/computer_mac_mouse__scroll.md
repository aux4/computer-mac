#### Description

With `--app`, scrolls in the target app. `--dy` is the vertical delta in pixels
(negative scrolls down), `--dx` the horizontal delta. `--x`/`--y` pick where to scroll — **relative to the
app's front window with `--app`**, screen points without; if omitted, the focused element's scroll area is
used. Requires the Accessibility permission.

For targeted scrolling, `--mode auto` works **in the background**: the scroll area at that point is
scrolled by moving its scroll bar through Accessibility (`"method":"accessibility"`, with the new
`vertical`/`horizontal` position from `0` to `1`). With `--app`, if there's no accessible scroll area, a
scroll event is posted to that app only (`"method":"postToPid"`). Otherwise `auto` falls back to a real
scroll wheel event at the point, then restores the cursor and frontmost app. `--mode background` errors
instead of falling back; `--mode foreground` uses real wheel input.

**Note:** pass negative values with `=`, e.g. `--dy=-200`.

With `--format interactive`, successful actions on an app include the updated `state` when available. If `stateNote` appears, inspect the app before continuing. The platform command defaults to a JSON receipt.

With no target, `mouse scroll` sends a wheel event at the current mouse position without moving the pointer.
It scrolls down by about 200 pixels. Use `--direction up` to reverse it or `--direction down --dy 400` to set the distance.
An explicit direction uses the magnitude of `--dy`. A horizontal-only `--dx` keeps vertical movement at zero.
Pass `--app`, coordinates, or `--mode background` for app-targeted scrolling.

#### Usage

```bash
aux4 computer mac mouse scroll [--direction up|down] [--x <x> --y <y>] [--dx=<pixels>] [--dy=<pixels>] [--app <name>] [--mode auto|background|foreground] [--format interactive|json]
```

--x      X coordinate to scroll at (window-relative with `--app`, screen points without)
--y      Y coordinate to scroll at (window-relative with `--app`, screen points without)
--dx     Horizontal scroll delta in pixels (default: `0`)
--dy     Vertical scroll delta in pixels, negative scrolls down (default: `0`)
--app    App to target instead of the pointer
--mode   `auto`, `background` or `foreground` (default: `auto`)

#### Example

```bash
aux4 computer mac mouse scroll
aux4 computer mac mouse scroll --direction up
aux4 computer mac mouse scroll --direction down --dy 400
```

```bash
aux4 computer mac mouse scroll --app TextEdit --x 290 --y 250 --dy=-400
```

```json
{"app":"TextEdit","dx":0,"dy":-400,"method":"accessibility","mode":"background","screen":{"x":442,"y":323},"vertical":0.317}
```

#### Action feedback

Use `--feedback auto|changes|state|screen|none` to select feedback. Screen saves a temporary PNG. Add `--stable 300ms` to wait for a quiet accessibility view with auto, changes or state.

Use `--expect-text` and/or `--expect-role`, or `--expect-dialog true|false`, with an optional `--timeout 5s`. Check `executed`, `changed`, `verified` and `elapsed` in the receipt. Failed verification exits nonzero after the action. Inspect before retrying.

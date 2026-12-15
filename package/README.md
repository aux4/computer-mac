# aux4/computer-mac

Computer-use for AI agents on macOS. A native Swift CLI (no Python/Node/cliclick dependency) that lets an
agent see the screen and act on it: take screenshots, read the text on screen (OCR), wait for something to appear, read the accessibility tree, find and click UI
elements, type text, press keyboard shortcuts, use menus, select text, set fields, answer dialogs, scroll,
drag, control the clipboard, and manage apps, files and windows. All commands print JSON to stdout, and
every action is recorded in an action log that a stop switch can halt at once.

It is built to **work alongside the person using the Mac**: actions run in the background by default —
on an app that isn't in front, without moving the mouse cursor or changing the frontmost app — and fall
back to real input only when the background isn't possible.

It is the **macOS provider of [aux4/computer](https://hub.aux4.io/r/public/packages/aux4/computer)** (provider
contract 2): on a Mac, the generic `aux4 computer <command>` runs the same command here, and
`aux4 computer mac <command>` keeps working directly. The two share one stop switch and action log, and the
`aux4/computer` AI skill (`aux4 ai skill computer prompt`) includes this package's macOS notes.

This package is **darwin-only** (macOS). It ships native binaries for `darwin/arm64` and `darwin/amd64`.

## Installation

```bash
aux4 aux4 pkger install aux4/computer-mac
```

This also installs its dependency `aux4/computer`.

## Observing changes and controlling input

Use the 2.1 core with a matching provider. Start with `state` for a single view. Use `wait` for a known condition and `watch` when several kinds of change could matter.

```bash
aux4 computer wait --app Editor --change true --stable 500ms --timeout 10s
aux4 computer wait --app Editor --dialog true
aux4 computer wait --app Editor --focus true
aux4 computer wait --app Editor --element 0.3 --enabled true --value Ready
aux4 computer watch --app Editor --interval 250ms --timeout 30s
aux4 computer screen watch --region 10,20,400,300 --limit 1 --timeout 5s
```

The first sample sets the baseline. `--stable` alone can succeed without any change. Add `--change true` to require a transition first. Text, role and disappearance checks still use the provider’s native wait. Run them separately from change checks.

A watch emits one JSON object per change. Events include `element.changed`, `element.added`, `element.removed`, `dialog.opened`, `dialog.closed`, `focused.changed`, `windows.changed` and `screen.changed`. Screen observation compares captured PNGs, returns hashes and removes each temporary image. Use `screen capture` for the actual pixels. A fixed region uses display coordinates and cannot be combined with an app. Sampling can miss brief changes between observations.

### Feedback after an action

```bash
aux4 computer element click --app Editor --element 0.3 --feedback changes --stable 300ms
aux4 computer keyboard press enter --feedback state
```

- `auto` is the shared CLI default for app interactions. It adds `state` and, when a baseline is available, `changed` and `changes`.
- `changes` returns the receipt and differences without a full tree. `changed: false` means the sampled views matched. Check the intended result before retrying an action.
- `state` requests a fresh accessibility view. `screen` explicitly saves a temporary PNG and returns its capture receipt. Remove that file when finished.
- `none` keeps only the action receipt. Direct provider actions default to raw receipts. Supply `--feedback` to opt in.

Use `--stable` with state or change feedback to wait for a quiet period after a successful action. A missing view or `stable: false` never triggers another action.

### Shared observation sessions

```bash
aux4 computer session start editor --app Editor --interval 300ms --timeout 10m
aux4 computer wait --session editor --stable 500ms
aux4 computer session snapshot editor
aux4 computer watch --session editor --timeout 10s
aux4 computer session pause editor
aux4 computer session resume editor
aux4 computer session stop editor
```

The local worker holds the latest observation in memory. `session info` shows its sequence number and `session list` shows active workers. Pause clears the view. Sessions expire after 30 minutes by default. Each session has one target. Use `--source screen` or `--region` at startup for visual checks. The worker polls the provider and clients can reuse the latest sample. It does not record a video or retain event history. The automation stop switch blocks input and leaves read-only observation available.

### Verify an action

```bash
aux4 computer element inspect --app Editor --element 0.3
aux4 computer element click --app Editor --element 0.3 --expect-text Saved --timeout 5s
```

Use `--expect-text`, `--expect-role`, or both to check the result with the provider's wait command. Use `--expect-dialog true` or `false` separately. The default verification timeout is five seconds. The receipt includes `executed`, `verified`, `changed` and `elapsed` in seconds. A null change means comparison was unavailable. On failed verification the command exits nonzero and writes the receipt to stderr. Inspect the result before considering another action. The command never retries the action.

Use the current reference for `element focus`, `invoke`, `expand` or `collapse`. Support depends on the control's native accessibility actions. `element hover` and `element scroll` use the center of the element on the foreground desktop. Make sure the target is visible and unobstructed.

### Inspect the screen

```bash
aux4 computer inspect --x 450 --y 320
aux4 computer screen pixel --x 450 --y 320
aux4 computer screen inspect --x 450 --y 320
aux4 computer screen find --image icon.png --threshold 0.98
aux4 computer screen find --text "Continue"
aux4 computer screen diff --before a.png --after b.png
aux4 computer screen stream --region 10,20,400,300 --limit 2 --timeout 5s
```

`inspect` combines the current app, window, smallest matching control, available actions, color and OCR. Accessibility and OCR failures appear separately. `screen inspect` uses only pixels and OCR. Use `--input image.png` with screen pixel, inspect or find to examine a file. Image matching compares same-size RGB samples, ignores fully transparent template pixels and reports an approximate similarity score. Use 1 for exact matching. Coordinates refer to the captured image. Check scaling before acting on a different display.

`screen diff` reports a pixel count and the smallest rectangle containing every change. Live `screen watch` adds a diff to change events. The rectangle is relative to the captured region. `screen stream` sends an initial PNG and changed frames as base64 JSON Lines. Bound streams with a timeout or frame limit and treat the output as private.

### Clipboard and annotations

```bash
aux4 computer clipboard write --file note.txt
aux4 computer clipboard write --text "Ready"
aux4 computer clipboard formats
aux4 computer clipboard read --output note.txt
aux4 computer clipboard watch --timeout 10s
aux4 computer clipboard clear
aux4 computer overlay highlight --element 0.3 --duration 2s
aux4 computer overlay circle --x 100 --y 100 --radius 30
aux4 computer overlay rectangle --x 10 --y 20 --width 80 --height 40
aux4 computer overlay arrow --x 20 --y 30 --toX 80 --toY 90
aux4 computer overlay text --x 10 --y 20 --text "Click here"
aux4 computer overlay draw --path points.json
aux4 computer overlay clear
```

Use a .png file for clipboard images. Other files use UTF-8. Clipboard watch emits change events without content. Linux compares clipboard data and can miss identical writes. Annotations pass pointer events through to the desktop. Each replaces the previous annotation, expires after three seconds by default and can stay for up to a minute. Draw uses the same path format as mouse drag.

### Control sessions and takeover

```bash
aux4 computer event watch --timeout 5s
aux4 computer session start editor --app Editor --control true
aux4 computer session snapshot editor
aux4 computer session execute editor --action "keyboard press" --args '{"key":"enter"}'
aux4 computer session info editor
aux4 computer session stop editor
```

Observation is the default. Explicit control opens a persistent local input device. Wait for a completed sample before sending an action. The worker accepts keyboard press and hold, plus mouse click, move, hover and drag. Arguments are JSON strings. It serializes requests and invalidates the sample after each action. An app target requires that app to be frontmost at dispatch. Pointer targets must be inside a visible window of the scoped app. Coordinates remain global. App scope cannot prevent another application from taking focus during an action.

Physical input pauses the control session and interrupts its gesture. Press Escape twice within 600 ms while monitoring to activate the shared stop switch. Use `aux4 computer resume` to clear the switch, then `aux4 computer session resume editor` and wait for a fresh snapshot. These controls apply to the session worker. Independent CLI actions still require the shared stop switch. Losing the native monitor pauses execution. Restart the session to reconnect.

`event watch` reports physical input categories without key contents. Linux also reports X11 window and root changes. Windows reports foreground window changes. Accessibility and screenshot watches sample the view periodically. Short transitions can occur between samples.

Linux input and overlays require X11, with XTEST and Shape respectively. Native events require xinput and stdbuf with access to the XInput2 root subscription. Clipboard file operations use xclip. macOS requires Input Monitoring for control sessions, Accessibility for input and Screen Recording for live pixels. Windows uses an interactive desktop and Windows PowerShell for clipboard files and overlays.

### Foreground input

```bash
aux4 computer mouse hover --x 100 --y 200 --duration 300ms
aux4 computer keyboard hold shift --duration 500ms
aux4 computer mouse down --button left
aux4 computer mouse move --x 120 --y 250 --duration 300ms
aux4 computer mouse up --button left
aux4 computer mouse drag --path points.json --duration 1s
```

A path is a JSON array such as `[{"x":20,"y":40},{"x":80,"y":60},{"x":90,"y":120}]`. Use 2 to 4096 integer points. Foreground input goes to the active desktop. Check focus first. Pair `down` with `up`. The owner releases after 15 seconds by default, after a specified duration of at most one minute, or when automation stops. Linux requires X11 and XTEST. macOS requires Accessibility permission.

## Provider info and notes

```bash
aux4 computer mac provider info
aux4 computer mac provider notes
```

`provider info` describes this provider for `aux4/computer` as JSON: `provider` (`mac`), `contract` (`2`), `platform`
(`darwin/arm64` or `darwin/amd64`), `version`, boolean `capabilities` (`background`, `screen ocr`, `annotate`, `menu list`,
`dialog read`, `window`, `clipboard`, ...), `provider permissions` (same shape as `provider permissions`) and where the shared stop switch and
log live (`stateDir`, `stopFile`, `logFile`). `aux4 computer provider list` uses it to list this package as a contract 2
provider.

```json
{"contract":2,"package":"aux4/computer-mac","platform":"darwin/arm64","provider":"mac","version":"2.0.0","capabilities":{"background":true,"ocr":true,"annotate":true,"...":true},"permissions":{"accessibility":{"granted":true,"guidance":"Accessibility access is granted."},"screenRecording":{"granted":true,"guidance":"Screen Recording access is granted."}},"stateDir":"/Users/sally/Library/Application Support/aux4-computer"}
```

`provider notes` prints the macOS specifics for agents as markdown: the permissions macOS asks for, what works in the
background (editing menu items such as Copy, Paste and Select All are disabled while an app is in the background), the
silent data-loss warning, the slow first OCR run, Retina coordinates and how labels differ between macOS versions.

## Permissions

Before anything else, check what this Mac has granted to the terminal/app running aux4:

```bash
aux4 computer mac provider permissions
```

```json
{
  "accessibility": { "granted": false, "guidance": "Open System Settings > Privacy & Security > Accessibility and enable this terminal/app. Shortcut: open \"x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility\"" },
  "screenRecording": { "granted": false, "guidance": "Open System Settings > Privacy & Security > Screen Recording and enable this terminal/app. Shortcut: open \"x-apple.systempreferences:com.apple.preference.security?Privacy_ScreenCapture\"" }
}
```

- **Accessibility** is required for `element read`, `element find`, `state`, `menu list`, `element select`, `element set`, `dialog read`, `mouse click`,
  `mouse move`, `mouse drag`, `keyboard type`, `keyboard shortcut`, `mouse scroll` and `app focus`.
- **Screen Recording** is required for `screen capture` and `screen ocr` (except `screen ocr --image`).

Every command that needs a permission that isn't granted returns a clear JSON error with the exact System
Settings pane to open — never a silent no-op.

## Background mode (default)

Every action takes `--mode`:

| Mode | Behavior |
|------|----------|
| `auto` (default) | Act in the background; if that isn't possible, fall back to real input, then restore the cursor position and the previously frontmost app |
| `background` | Act in the background only; error instead of falling back |
| `foreground` | Always use real mouse/keyboard input |

Every action's JSON says what happened: `"mode":"background"` or `"mode":"foreground"`, plus a
`fallbackReason` (and what was `restored`) when `auto` fell back.

Pass `--app <name>` to target an app that isn't in front; without it, the frontmost app is the target.

| Command | In the background | Falls back to real input when |
|---------|-------------------|-------------------------------|
| `mouse click --x --y` / `--element` | Presses the app's accessibility element at that point (even if its window is covered); a text field/area gets the focus | Nothing pressable at the point; `--count 2` (double-click) |
| `keyboard type` | Inserts the text at the app's text cursor via Accessibility | The focused element doesn't accept text that way |
| `clipboard copy` | Reads the app's selected text and puts it on the clipboard | The app doesn't expose its selection or an enabled Copy menu item |
| `clipboard paste` | Inserts the clipboard text at the app's text cursor | The focused element doesn't accept text that way |
| `keyboard shortcut --app` | Presses the app's enabled menu item for that shortcut, or sends the keys to the app if it's already in front; `cmd+a` selects the focused text via Accessibility | No enabled menu item — e.g. `cmd+z` in a background app |
| `menu click --path` | Presses the menu item via Accessibility, without opening the menu | The item is disabled while the app is in the background (Close, Undo, Copy…) |
| `element select` | Sets the text selection of the focused (or given) element via Accessibility | The element doesn't take an accessibility selection (`--all` then presses `cmd+a`) |
| `element set` | Sets the value / presses the checkbox / picks the option via Accessibility | The app refuses the change while in the background (retried in front) |
| `dialog click --button` | Presses the dialog's button via Accessibility | The button can't be pressed in the background (pressed in front) |
| `mouse scroll` | Moves the scroll area's scroll bar via Accessibility (or posts the scroll to the app with `--app`) | No scroll area at the point and no `--app` |
| `app open` | Launches / opens a file or URL without activating; leaves an already-running app as it is | — |
| `screen capture --app` | Captures the app's window even when covered | — |
| `screen ocr --app` | Reads the text in the app's window even when covered | The window isn't on screen (app hidden, window on another Space) |

**Always foreground:** `app focus`, `mouse move`, `mouse drag`, and `keyboard shortcut` without `--app` (a system-wide hotkey such
as `cmd+space`).

### Coordinates

With `--app`, `--x`/`--y` are **relative to that app's front window** — the same space as a
`screen capture --app` image (divide image pixels by its `scale`) and `element find --app`'s `windowCenter`. The
screenshot output includes the window's `frame` in screen points, and `screen ocr --app` reports a `windowCenter`
for every line of text it reads. Without `--app`, coordinates are screen points.

```bash
aux4 computer mac screen capture --app Calculator --output /tmp/calc.png
aux4 computer mac mouse click --app Calculator --x 34 --y 211
```

```json
{"action":"AXPress","app":"Calculator","button":"left","count":1,"element":{"label":"7","role":"AXButton"},"mode":"background","screen":{"x":496,"y":610},"x":34,"y":211}
```

### Reading the screen and acting on controls

Agents should omit `--format`. The default keeps the control references and updated state needed to act.
For reading OCR alone, plain text is shorter. CLI callers can request it with `--format text`.

The shared CLI defaults to interactive feedback. Direct platform actions default to JSON. Use `--format interactive` for updated controls.
`aux4 computer state --app Notes` returns compact JSON. Match a label in `elements`, look up its `action` in
`commands`, then substitute the current app, `ref` and requested value. For example, `fill` uses
`aux4 computer element set --app Notes --element 0.2 --value "Meeting"` when the field’s current ref is `0.2`.

After an edit or click, read the updated view in the receipt’s `state`. Check the result and use the new refs.
If `state` is null, read `stateNote` and inspect the app before acting again. Closing or hiding the app skips
the refresh. Use `--format json` for native geometry or the original action receipt.

`aux4 computer screen ocr --app Notes` returns compact matches in reading order. OCR text alone cannot establish
what is clickable. Use `--format text` for plain lines or `--format json` for full match geometry.

## Version 2 command groups

Use the 2.1 core and a matching provider. The public groups are `app`, `window`, `mouse`, `keyboard`, `clipboard`, `screen`, `element`, `menu`, `dialog`, `process`, `session` and `provider`.
The root retains `state`, `wait`, `watch`, `stop`, `resume` and `log`. Run `aux4 computer mac <group> --help` for options.

```bash
aux4 computer mac app list
aux4 computer mac window list
aux4 computer mac element find Save --app Editor
aux4 computer mac element click --app Editor --element 0.1
aux4 computer mac menu list --app Editor
aux4 computer mac menu click --app Editor --path "File > Save"
aux4 computer mac dialog read --app Editor
aux4 computer mac dialog click --app Editor --button "Cancel"
```

Use current references from the app. `window list` shows visible windows across apps. Add `--app` for one app’s windows, including minimized ones.

## Local processes

```bash
aux4 computer mac process list
aux4 computer mac process find --name editor
aux4 computer mac process info --pid 1234
aux4 computer mac process start --command aux4 --args '["--help"]'
aux4 computer mac process wait --pid 1234 --timeout 10s
```

The core runs local processes for each platform. `start` accepts an executable and a JSON array of strings, starts it without an implicit shell and returns its PID. Standard streams are disconnected.
Use `process suspend --pid 1234` and `process resume --pid 1234` to pause and continue a process.
`process terminate` requests shutdown with SIGTERM or Windows WM_CLOSE. Windows requires a window for this request.
`process kill` forces exit and can lose unsaved work. Both require an explicit `--pid`. The stop switch blocks all process changes, including `process resume`.
The commands check ownership and protect the current command, its ancestors and critical system processes. The log omits launch arguments.

## Mouse and keyboard

Use `aux4 computer mac mouse --help` for pointer commands and `aux4 computer mac keyboard --help` for text and keys.
Version 2 requires grouped commands. Update the core and platform package together.

```bash
aux4 computer mac mouse cursor
aux4 computer mac mouse move --x 100 --y 200
aux4 computer mac mouse click --x 100 --y 200
aux4 computer mac mouse drag --x 100 --y 200 --toX 300 --toY 200
aux4 computer mac keyboard type "Hello world"
aux4 computer mac keyboard shortcut enter
```

## Screenshots, scrolling and clipboard

```bash
aux4 computer mac screen capture --output screen.png
aux4 computer mac screen capture --region select --clipboard true
aux4 computer mac screen capture --region 50,80,640,360 --output area.png --clipboard true
```

Omit `--region` to capture the full display. Use `--region select` to drag a rectangle or press Escape to cancel.
For scripts, pass `--region x,y,width,height` in points from the top left of the chosen display.
The rectangle must fit inside that display. Cropping happens before resizing to `--maxWidth`.
Use regions without `--app` or `--annotate`.

With `--clipboard true`, the command copies the image and returns `"clipboard": true`.
Add `--output` to save the same image as a PNG too. With neither option, the command saves a temporary PNG.
The stop switch blocks clipboard writes.

With no target, `mouse scroll` sends a wheel event at the current mouse position without moving the pointer.
It scrolls down by about 200 pixels. Use `--direction up` to reverse it or `--direction down --dy 400` to set the distance.
An explicit direction uses the magnitude of `--dy`. A horizontal-only `--dx` keeps vertical movement at zero.
Pass `--app`, coordinates, or `--mode background` for app-targeted scrolling.

```bash
aux4 computer mac mouse scroll
aux4 computer mac mouse scroll up
aux4 computer mac mouse scroll --direction down --dy 400
aux4 computer mac clipboard copy --text "Hello"
aux4 computer mac clipboard read
```

## Commands

### Seeing the screen

```bash
aux4 computer mac screen capture [--output file.png] [--display 0] [--app "Safari"] [--maxWidth 1568]
aux4 computer mac screen capture --app "Calculator" --annotate true [--roles actionable|all] [--limit 150]
aux4 computer mac screen list
aux4 computer mac mouse cursor
```

`screen capture` captures a display (via `--display`, index from `computer mac screen list`) or a specific app's
front window (via `--app`), even when it's covered by other windows. The image is resized down to `--maxWidth` (default `1568`, a sane upper
bound for vision models) preserving aspect ratio, and saved as PNG to `--output` (or a temp file if
omitted).

`--annotate true` turns the screenshot into a set-of-marks image for a vision model: a numbered box on each
actionable element (buttons, links, fields, checkboxes, menus, pop-ups, tabs, rows; `--roles all` adds text,
images and headings), and `marks` in the output tell the model what each number is and how to act on it:

```json
{
  "n": 10,
  "ref": "0.0.0.1.0.6",
  "role": "AXButton",
  "label": "7",
  "frame": {"x": 472, "y": 586, "width": 48, "height": 48},
  "center": {"x": 496, "y": 610},
  "windowCenter": {"x": 34, "y": 211},
  "image": {"x": 10, "y": 187, "width": 48, "height": 48}
}
```

Act on a mark by its `ref` (`element click --element 0.0.0.1.0.6 --app Calculator`) or its `windowCenter`; `image` is the
box in the PNG's pixels. Elements scrolled out of view are left out; past `--limit` marks the output says
`truncated`. Without `--app`, the frontmost app's windows are annotated.

### Three ways to look at an app

| Command | What it asks | Good for |
|---------|--------------|----------|
| `element read` / `element find` | The app itself, through Accessibility: the elements it exposes, with roles, labels, values and frames | Exact labels and values, clicking by `ref`; fast and precise when the app exposes its UI |
| `screen capture` | The pixels: an image of the screen or a window | Giving a vision model the full picture: layout, icons, colors, anything drawn |
| `screen ocr` | The pixels, read as text: each line with its position in click coordinates | Text the accessibility tree doesn't expose (canvas UIs, images, remote desktops), and checking what is actually shown |

All three work on a covered window with `--app`, and their positions line up: a `element find --app` match's
`windowCenter`, an `screen ocr --app` match's `windowCenter`, and a point in a `screen capture --app` image (divided by
its `scale`) can all be passed to `mouse click --app --x --y`.

### Reading text from pixels

```bash
aux4 computer mac screen ocr [--app "Calculator"] [--image file.png] [--text "1,792"] [--level accurate|fast] [--languages en-US,pt-BR] [--timeout 60s]
```

`screen ocr` recognizes text on this Mac (no network, nothing to download) in the main display, in an app's
front window (`--app`, even when covered), or in an existing PNG (`--image`, no Screen Recording needed).
Each line of text is an entry in `matches` (the same key as `element find`) with `text`, `confidence` (`0`–`1`),
a `frame` and a `center` in screen points, plus a `windowCenter` with `--app`. `--text` keeps only the
lines containing that text (ignoring case, whitespace and commas, so `1792` matches `1,792`; no match is an empty `matches` array,
not an error) and adds a `match` with the position of just that text.

```bash
aux4 computer mac screen ocr --app Calculator --text "1,792"
```

```json
{"app":"Calculator","height":408,"level":"accurate","matches":[{"center":{"x":645,"y":511.5},"confidence":1,"frame":{"height":33,"width":74,"x":608,"y":495},"match":{"center":{"x":645,"y":511.5},"frame":{"height":33,"width":74,"x":608,"y":495},"windowCenter":{"x":183,"y":112.5}},"text":"1,792","windowCenter":{"x":183,"y":112.5}}],"mode":"background","scale":2,"source":"window","text":"1,792","width":230,"window":{"frame":{"height":408,"width":230,"x":462,"y":399},"id":331,"title":"Calculator"}}
```

**Note:** very small or low-contrast text can be missed or misread, and `--level fast` is much weaker
than the default `accurate` (on light-on-dark UIs it may find nothing). Check `confidence`, and prefer
`element find` when the app exposes the element.

`screen ocr` never runs past `--timeout` (default `60s`): it exits `1` with a JSON error on stderr, e.g.
`{"error":"Text recognition did not finish within 60s","phase":"recognition",...}`, and puts back the
frontmost app if it had brought one forward. A screen capture that doesn't respond within 10s fails
with `{"error":"Screen capture did not respond within 10s","phase":"capture"}`.

**Note:** on a Mac with a Neural Engine, the first recognition after installing or updating the package
takes about 30s while macOS prepares its text models; after that each call takes a fraction of a
second. It takes longer while macOS's Neural Engine compiler is busy with other requests. If a call
times out during that preparation, the error says so (`note`), and the preparation finishes in the
background (`"warmup":true`) so the next call is fast.

### Waiting for something to appear

```bash
aux4 computer mac wait [--text "1792"] [--role AXButton] [--app "Calculator"] [--gone true] [--source auto|ax|ocr] [--timeout 10s] [--interval 500ms]
```

`wait` blocks until text or an element appears — checking the app's accessibility tree first, then
its window's pixels with OCR when the tree has no match — or, with `--app` alone, until the app has an
on-screen window. `--gone true` waits until it's no longer there. It returns as soon as the condition
holds, with how long it `waited`, the `source` that saw it (`ax`, `screen ocr` or `app`) and the same `matches`
as `element find`/`screen ocr`/`window list`, ready for `mouse click`. Text matching ignores case, whitespace and commas, so
`1792` matches `1,792`.

```bash
aux4 computer mac wait --app Calculator --text 1792
```

```json
{"app":"Calculator","matches":[{"center":{"x":645,"y":511},"label":"Edit field","ref":"0.0.0.0.1.0.0.0.0.0","role":"AXStaticText","value":"1,792","windowCenter":{"x":183,"y":112}}],"source":"ax","waited":1.7}
```

On timeout (`--timeout` takes `500ms`, `10s`, `2m`; default `10s`) it exits `1` with a JSON error on stderr
naming the condition and what it saw on the last check (the first texts from accessibility and OCR,
and whether the app was running with a window), so an agent can tell a wrong guess from a slow app.
It always stops at `--timeout`, even when an app stops answering or a screen capture stalls. `wait`
only reads: it never moves the cursor or brings an app forward.

### One call to see where things stand

```bash
aux4 computer mac state [--app "TextEdit"] [--depth 3] [--limit 120]
```

`state` returns the frontmost app, the target app (`pid`, `bundleId`, `hidden`), its windows (`title`,
`frame`, `main`/`focused`/`minimized`), the focused element (shaped like a `element find` match), the open dialog if
any, and a compact tree of the window's actionable and text elements — each with a `ref` to act on. Layout
groups are skipped, `--depth` counts levels of meaningful elements, and the list is capped (`truncated` and
a `note` say when there's more). Small enough to hand to an agent on every step.

```json
{"app":{"bundleId":"com.apple.calculator","frontmost":false,"hidden":false,"name":"Calculator","pid":62830},"dialog":null,"elements":[{"frame":{"height":36,"width":73,"x":609,"y":488},"label":"Edit field","ref":"0.0.0.1.0.1.0","role":"AXStaticText","value":"1,792"},{"frame":{"height":48,"width":48,"x":526,"y":532},"label":"All Clear","ref":"0.0.0.1.0.3","role":"AXButton"}],"frontmost":{"bundleId":"com.anthropic.claudefordesktop","name":"Claude","pid":49456},"windows":[{"frame":{"height":408,"width":230,"x":462,"y":399},"main":true,"ref":"0","title":"Calculator"}]}
```

### Reading the UI

```bash
aux4 computer mac element read [--app "TextEdit"] [--depth 10]
aux4 computer mac element find "Save" [--role AXButton] [--app "TextEdit"]
```

`element read` walks the accessibility tree of the frontmost app (or `--app`) and returns a flat list of elements
with a `ref`, `role`, `label`, `value`, `frame` and `enabled`/`focused` state. `element find` filters that same
tree by text and/or role and includes a `center` point (screen points) for each match, plus a
`windowCenter` (relative to the app's window) with `--app`. A `ref` is only valid against the
current state of that app — read/find again if the UI has changed.

**Note:** when an element exposes no `AXTitle`/`AXDescription` (e.g. NSSavePanel's file name field and
its "File Format" pop-up both report an empty label), `label` falls back to the element's
`AXTitleUIElement` pointer, then to the nearest static text to its left on the same row, then to the
nearest one directly above. This applies to `element read`, `element find`, `state` and `dialog read` alike, so an agent can
tell an unlabelled name field (`label: "Save As:"`) apart from an unlabelled format pop-up
(`label: "File Format:"`) instead of seeing `label: ""` for both.

### Acting on the UI

```bash
aux4 computer mac mouse click --x 100 --y 200 [--app "Calculator"] [--button left|right] [--count 2] [--mode auto]
aux4 computer mac element click --element 0.2.1 [--app "TextEdit"]
aux4 computer mac mouse scroll [--x 100 --y 200] --dy=-200 [--app "TextEdit"]
aux4 computer mac mouse move --x 100 --y 200
aux4 computer mac mouse drag --x 100 --y 200 --toX 400 --toY 200
```

Clicking by `--element` (a `ref` from `element read`/`element find`) presses that element directly. Clicking by
`--x`/`--y` presses whatever element is at that point, in the background; see the table above for when it
falls back to a real mouse click. Pass negative scroll deltas with `=` (`--dy=-200`).

### Menus, selections, fields and dialogs

```bash
aux4 computer mac menu list [--app "TextEdit"] [--depth 2]
aux4 computer mac menu click --app "TextEdit" --path "Format > Font > Bold"
aux4 computer mac element select --app "TextEdit" --all true
aux4 computer mac element select --app "TextEdit" --text "aux4" [--occurrence 2]
aux4 computer mac element select --app "TextEdit" --start 0 --length 5 [--element 0.0.0]
aux4 computer mac element set --app "TextEdit" --element 0.0.0 --value "new text"
aux4 computer mac element set --app "System Settings" --element 0.1.3 --checked true
aux4 computer mac element set --app "TextEdit" --element 0.2.4 --option "Helvetica"
aux4 computer mac dialog read [--app "TextEdit"]
aux4 computer mac dialog click --app "TextEdit" --button "Don't Save"
```

- `menu list` lists the menu bar as a tree (`title`, `ref`, `checked`, `keyboard shortcut`, `enabled`, `children`), or
  presses an item by path. Titles match case-insensitively and a trailing `…` is optional; when one doesn't
  match, the error lists what's available at that level.
- `element select` selects text in the app's focused element (or `--element`) and returns the `selected` text and
  its `range`; `clipboard copy --app` then copies it, both in the background.
- `element set` sets a text field / text area / slider value, a checkbox state or a pop-up / combo box / radio group
  option, and returns the value `before` and `after`. With `--value` on a document window, see the silent
  data-loss note above.
- `dialog read` reports the open alert, sheet, dialog or save/open panel — `kind`, `title`, `text`, `buttons`
  (with `default`/`cancel` flags) and `fields` — or `null`; `--button` presses a button by title and says
  whether the dialog `closed`.

### Keyboard

```bash
aux4 computer mac keyboard type "Hello, world!" [--app "TextEdit"] [--delay 300]
aux4 computer mac keyboard shortcut "cmd+1" --app "Calculator"
aux4 computer mac keyboard shortcut "cmd+shift+4"
aux4 computer mac keyboard shortcut "enter"
```

`keyboard type` inserts unicode-safe text (emoji and non-ASCII included) into the app's focused element. `keyboard shortcut` parses a combo like `cmd+shift+4` —
modifiers (`cmd`/`command`, `shift`, `alt`/`option`, `ctrl`/`control`, `fn`) plus one key — and posts it as
a real key event — or, with `--app`, runs it in that app in the background when it can. Both accept an optional `--delay` (milliseconds) to wait before acting, useful right
after opening a panel like Spotlight.

### Clipboard

```bash
aux4 computer mac clipboard copy [--text "..."] [--app "TextEdit"]
aux4 computer mac clipboard paste [--text "..."] [--app "TextEdit"]
aux4 computer mac clipboard read
```

- `copy` — with `--text`, writes that text to the clipboard directly; without, copies the app's current
  selection (in the background when possible) and returns what was actually copied.
- `paste` — with `--text`, writes that text to the clipboard first, then pastes it into the app's focused
  element (in the background when possible); without, pastes whatever is already on the clipboard.
- `element read` — returns the current clipboard text with no side effects.

Text commands work with plain text. Use `screen capture --clipboard true` for images.

### Apps and windows

```bash
aux4 computer mac app list
aux4 computer mac window list
aux4 computer mac app open "TextEdit"
aux4 computer mac app open com.apple.TextEdit --hidden true
aux4 computer mac app open --file ~/notes.txt [--app "TextEdit"] [--wait 10s]
aux4 computer mac app open --url https://aux4.io
aux4 computer mac app focus "TextEdit"
aux4 computer mac window list "TextEdit"
aux4 computer mac window move --app "TextEdit" [--title notes | --index 0] --x 200 --y 150
aux4 computer mac window resize --app "TextEdit" --width 800 [--height 600]
aux4 computer mac window minimize|restore|close|raise --app "TextEdit" [--title notes]
aux4 computer mac window fullscreen true|false --app "TextEdit"
aux4 computer mac app hide "TextEdit"
aux4 computer mac app unhide "TextEdit"
aux4 computer mac app quit "TextEdit" [--force true] [--timeout 5s]
```

`app open` launches an app, or opens a file or URL (in `--app` or the default app), without bringing it to the
front (`--mode foreground` to bring it forward). `--wait` returns once the app shows a window — the file's
window with `--file` — including its `frame`; `--hidden true` launches it hidden. `app focus` always brings an
app to the front.

`window` acts on one of an app's windows (`--title`, `--index` from `window list`, or its main window)
through Accessibility, in the background: move, resize, minimize, restore, close (pressing the close button;
a "save changes?" sheet is reported as `dialog read`), enter or leave full screen. Each returns the window `before`
and `after`. `window raise` brings the app to the front, so it's always foreground. `window list` includes
hidden and minimized windows, which `window list` (on-screen windows of every app) leaves out.

`app hide`/`app unhide` hide an app or show it again without bringing it to the front. `app quit` asks an app to quit
without activating it and waits for it to exit; an app with unsaved changes may answer with a sheet, which
`app quit` returns as `dialog read` (`terminated: false`) for you to answer with `dialog click --button`. `--force true`
kills it (unsaved changes are lost); force-quitting Finder and quitting the Dock, loginwindow and other session
processes are refused.

**Note:** text written through Accessibility (`element set --value`, or `keyboard type`/`clipboard paste` in the background) doesn't
mark a document as edited, so closing or quitting may discard it without asking. When this applies, the command's
output adds `"documentEdited": false` and a `"warning"` telling you to save explicitly
(`keyboard shortcut cmd+s --app <name>` or `menu click --path "File > Save"`) or to use `--mode foreground` for real keystrokes.

Wherever `--app` is accepted, the app can be given by name or by bundle id (`com.apple.TextEdit`).

## Action log and stop switch

```bash
aux4 computer mac log [--limit 20]
aux4 computer mac stop
aux4 computer mac resume
```

Every command that sends input or changes state (`mouse click`, `keyboard type`, `keyboard shortcut`, `mouse scroll`, `mouse drag`, `mouse move`,
`element set`, `element select`, `menu click --path`, `dialog click --button`, `clipboard copy`/`paste`, `app open`, `app focus`, `window`
(except `list`), `app quit`, `app hide`, `app unhide`) appends one
JSON line to `~/Library/Application Support/aux4-computer/actions.jsonl` (readable only by the user) — time,
`provider` (`mac`), command, app, arguments, mode and result or error — including attempts that failed or were
refused. Typed text is cut to a short prefix plus its length. The file is rotated at 10MB. `log` prints the most
recent entries (also those older releases wrote to `~/Library/Logs/aux4-computer-mac`).

`stop` turns on the stop switch (a `STOP` file in `~/Library/Application Support/aux4-computer`): every
input or state command then refuses with a clear JSON error until `resume`, while read-only commands
(`state`, `element read`, `element find`, file-only `screen capture`, `screen ocr`, `wait`, listing menus or dialogs) keep working. Setting
`AUX4_COMPUTER_STOP=1` in an agent's environment stops it the same way.

The stop switch and the log are **shared with `aux4/computer`** and its other providers: `aux4 computer stop` stops
`aux4 computer mac ...` called directly too, and `aux4 computer log` shows this package's entries. For one release the
old stop file (`~/Library/Application Support/aux4-computer-mac/STOP`) and `AUX4_COMPUTER_MAC_STOP=1` still stop input.

```json
{"command":"mouse click","error":"Stopped: aux4 computer mac is not sending input or changing state (/Users/sally/Library/Application Support/aux4-computer/STOP exists). Run 'aux4 computer resume' (or 'aux4 computer mac resume') to allow it again.","stopped":true}
```

### Example: work in TextEdit without interrupting the user

```bash
aux4 computer mac app open --file ~/notes.txt --app "TextEdit" --wait 10s
aux4 computer mac state --app "TextEdit"
aux4 computer mac element select --app "TextEdit" --all true
aux4 computer mac clipboard copy --app "TextEdit"
aux4 computer mac menu click --app "TextEdit" --path "Format > Make Plain Text"
aux4 computer mac dialog click --app "TextEdit" --button "OK"
aux4 computer mac keyboard type "hello from an agent" --app "TextEdit"
aux4 computer mac clipboard paste --text " and a pasted line" --app "TextEdit"
aux4 computer mac screen capture --app "TextEdit"
aux4 computer mac screen ocr --app "TextEdit" --text "hello from an agent"
```

### Example: open Spotlight, launch an app, type and paste (foreground)

```bash
aux4 computer mac keyboard shortcut "cmd+space"
aux4 computer mac keyboard type "TextEdit" --delay 300
aux4 computer mac keyboard shortcut "enter" --delay 200
aux4 computer mac keyboard type "hello from an agent" --delay 800
aux4 computer mac keyboard shortcut "cmd+a"
aux4 computer mac clipboard copy
aux4 computer mac clipboard read
aux4 computer mac clipboard paste --text "replaced via agent"
```

## AI skill

```bash
aux4 ai skill computer prompt
```

The skill comes from `aux4/computer`: the generic method followed by this package's macOS notes
(`aux4 computer mac provider notes`). `aux4 ai skill computer-mac prompt` still prints the same skill, as a deprecated alias
kept for one release. The methodology tells agents to start from `state`, find elements with `element find` (and `screen ocr` when the text isn't in the
accessibility tree), look with `screen capture --annotate` when they need to see the layout, act by element ref, menu
path, `element set` and `element select` rather than coordinates and keystrokes, and `wait` for the result instead of sleeping; what
works in the background and when the foreground fallback happens; the coordinate rules; the stop switch and action
log; permissions; and troubleshooting.

## Output and errors

Every command prints a single JSON object to stdout. On failure (bad arguments, missing permission,
element not found, app not running) it prints `{"error": "..."}` and exits non-zero — agents should check
the exit code or the presence of an `error` key rather than parsing stdout as always-successful.

## Troubleshooting

### `screen ocr` (or OCR in `wait`) is slow or times out

On a Mac with a Neural Engine, macOS prepares its text-recognition model the first time a new install
of this package recognizes text (also after a macOS update or restart): that first call takes about
30s, then every call takes a fraction of a second. `screen ocr`'s default `--timeout` of `60s` covers it.
With a short deadline (for example `wait --timeout 5s`), OCR may not contribute on that first cold
call; the accessibility tree is still checked, and the error's `note`/`provider notes` says the model was still
being prepared. The preparation then finishes in the background (`"warmup":true`), so retry shortly.

If **every** call takes ~30s or longer, macOS's Neural Engine compiler is stuck or backed up: check
whether `ANECompilerService` sits at ~100% CPU (Activity Monitor or `ps -axo pcpu,comm | grep ANECompiler`),
stop any leftover `aux4-computer-mac` processes, and run `sudo killall ANECompilerService` (or restart
the Mac). Recognition is back to ~0.1–0.3s afterwards.

## Environment variables

| Variable | Effect |
|----------|--------|
| `AUX4_COMPUTER_STOP=1` | Stop switch for the processes that see it (alias: `AUX4_COMPUTER_MAC_STOP=1`) |
| `AUX4_COMPUTER_STATE_DIR` | Directory for the shared `STOP` file and `actions.jsonl` instead of `~/Library/Application Support/aux4-computer` (the old paths are then ignored) |
| `AUX4_COMPUTER_DRY_RUN=1` | Decide background or foreground and print the result without sending anything (alias: `AUX4_COMPUTER_MAC_DRY_RUN`) |
| `AUX4_COMPUTER_SIMULATE_BACKGROUND=unavailable` | Make every background attempt fail, to see the foreground fallback (alias: `AUX4_COMPUTER_MAC_SIMULATE_BACKGROUND`) |
| `AUX4_COMPUTER_DENY_PERMISSIONS=1` | Report Accessibility and Screen Recording as not granted (alias: `AUX4_COMPUTER_MAC_DENY_PERMISSIONS`) |

The same names work for every `aux4/computer` provider.

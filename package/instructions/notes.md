macOS provider (`aux4 computer mac <command>`, the same commands as `aux4 computer <command>`). Actions go to the
app through Accessibility without moving the cursor or bringing the app forward wherever macOS allows it.

### Permissions (TCC)

- **Accessibility** is needed to read the accessibility tree and to act (click, type, menu, set, window...).
- **Screen Recording** is needed for `screen capture`, `screen ocr` and `screen capture --annotate`.
- Both are granted to the app that runs the command (the terminal, or the app hosting the agent), in System Settings >
  Privacy & Security; that app must be restarted afterwards. `aux4 computer provider permissions` shows the state with the
  exact shortcut to open the right settings pane. Never try to grant them yourself -- ask the person.

### What works in the background

Background (`mode: "background"`): pressing buttons and menu items (AXPress), setting values, checkboxes and pop-ups,
selecting text, inserting text at the caret, scrolling, reading, screenshots and OCR of covered windows, opening
apps/files without activating them, moving/resizing/minimizing/closing windows, hiding/unhiding, quitting.

Needs the foreground (auto falls back; `--mode background` errors): keystrokes and shortcuts to an app that isn't
frontmost, multi-clicks, drag, and the few controls that ignore Accessibility presses while in the background.

- **Editing menu items are disabled in the background**: Copy, Cut, Paste, Undo, Select All (and their shortcuts)
  only work on the frontmost app. Use `element select --all true` / `element select --text "…"` and `clipboard copy|paste --app` instead
  -- they work on the text element directly.
- `menu click --path` presses other menu items (View, Format, File > New...) in the background.
- `app focus` and `window raise` always activate the app (foreground).

### Disabled menu items and no keyboard focus aren't always "background"

A disabled menu item's error, and `keyboard type`'s error when nothing is focused, name the real cause instead of
always blaming the background:

- If the app has **no window open at all**, or only a panel/sheet/system dialog (an Open or Save panel with
  no document yet, an alert), that's why a window-scoped item is disabled or nothing is focused -- not
  backgrounding. The remedy is to open or create a document (e.g. `menu click --path "File > New"`) or finish/close
  the panel, not `--mode foreground`.
- Only when the app genuinely has a document/standard window and isn't frontmost does the error say
  "disabled while in the background" and suggest retrying with `--mode foreground`.
- `keyboard type --mode auto` (the default) with nothing focused **errors** instead of sending blind keystrokes that
  would land nowhere while still looking like a success. `--mode foreground` still types real keystrokes as
  explicitly requested, but adds a `"warning"` when nothing is focused -- check it before assuming the text
  landed.

### Silent data loss (documentEdited)

Text written through Accessibility (`element set --value`, and `keyboard type` / `clipboard paste` in the background) does **not** mark
a macOS document as edited. Closing the window or quitting the app can then discard it **without a save prompt**.
When this applies, the result includes `"documentEdited": false` and a `"warning"`. Save explicitly
(`menu click --app <App> --path "File > Save"`, or `keyboard shortcut cmd+s --app <App>` which falls back to the foreground) before
closing, or use `--mode foreground` so real keystrokes mark the document edited.

### OCR

- The first `screen ocr` (or `wait --source ocr`) after an install or a macOS update can take ~30s or time out: the system
  compiles its text-recognition model (Apple Neural Engine) on first use. Later calls take a fraction of a second.
- If it stays slow, ask the person to run `sudo killall ANECompilerService`, then retry.
- `--level fast` is quicker and less accurate; `--languages en-US,pt-BR` picks recognition languages.

### Coordinates and Retina

- Coordinates are screen points (not pixels), origin top-left of the main display; with `--app`, relative to the
  app's front window. On Retina displays one point is 2x2 pixels: screenshots report `scale`, and `image` boxes in
  `marks` are PNG pixels -- always click `center`/`windowCenter`, never image pixels.
- Displays left of or above the main one have negative coordinates: pass them with `=` (`--x=-200`).

### App names and labels

- `--app` takes the app's name (`Calculator`, `TextEdit`) or bundle id (`com.apple.TextEdit`).
- Labels differ between macOS versions. Calculator on macOS 26+ labels keys "All Clear", "Multiply", "Equals" and
  shows "1,792"; older versions use "AC"/"clear", "×", "=" and "1792". Search with `element find` (substring, case-insensitive)
  and match a list of candidates instead of hard-coding one label. Text matching in `wait` and `screen ocr --text` ignores
  commas, so `--text 1792` also matches "1,792".
- Refs are child-index paths (`0.0.3.1`) into the accessibility tree; a sheet is `--role AXSheet`.

### Stop switch and log on macOS

The shared state lives in `~/Library/Application Support/aux4-computer` (`STOP`, `actions.jsonl`). The stop file of
older computer-mac releases (`~/Library/Application Support/aux4-computer-mac/STOP`) and `AUX4_COMPUTER_MAC_STOP=1`
are still honoured. `aux4 computer stop` (or `aux4 computer mac stop`) stops every provider.

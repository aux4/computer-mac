#### Description

Shows a hidden app again **without** bringing it to the front: its windows come back behind the frontmost app. If
the app activates itself anyway, the user's frontmost app is put back (`restored`). Recorded in the action log and
refused while the stop switch is on.

With `--format interactive`, successful actions on an app include the updated `state` when available. If `stateNote` appears, inspect the app before continuing. Use `--format json` for the original receipt.

#### Usage

```bash
aux4 computer mac app unhide <app>
```

--app   Application name or bundle id

#### Example

```bash
aux4 computer mac app unhide TextEdit
```

```json
{
  "app": "TextEdit",
  "before": {
    "hidden": true
  },
  "changed": true,
  "hidden": false,
  "method": "NSRunningApplication.unhide",
  "mode": "background",
  "pid": 86813
}
```

#### Action feedback

Use `--feedback auto|changes|state|screen|none` to select feedback. Screen saves a temporary PNG. Add `--stable 300ms` to wait for a quiet accessibility view with auto, changes or state.

Use `--expect-text` and/or `--expect-role`, or `--expect-dialog true|false`, with an optional `--timeout 5s`. Check `executed`, `changed`, `verified` and `elapsed` in the receipt. Failed verification exits nonzero after the action. Inspect before retrying.

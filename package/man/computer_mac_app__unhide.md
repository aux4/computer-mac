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

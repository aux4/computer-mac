#### Description

Brings an already-running application to the foreground by name (case-insensitive, substring match
against the running app list). Fails if no running app matches. This is a foreground action by nature —
the output always says `"mode":"foreground"`. Most commands don't need it: `mouse click`, `keyboard type`, `mouse scroll`,
`keyboard shortcut` and `clipboard` act on a background app with `--app`.

With `--format interactive`, successful actions on an app include the updated `state` when available. If `stateNote` appears, inspect the app before continuing. Use `--format json` for the original receipt.

#### Usage

```bash
aux4 computer mac app focus <app>
```

app   Application name (positional)

#### Example

```bash
aux4 computer mac app focus "TextEdit"
```

```json
{"focused":"TextEdit","mode":"foreground","success":true}
```

#### Action feedback

Use `--feedback auto|changes|state|screen|none` to select feedback. Screen saves a temporary PNG. Add `--stable 300ms` to wait for a quiet accessibility view with auto, changes or state.

Use `--expect-text` and/or `--expect-role`, or `--expect-dialog true|false`, with an optional `--timeout 5s`. Check `executed`, `changed`, `verified` and `elapsed` in the receipt. Failed verification exits nonzero after the action. Inspect before retrying.

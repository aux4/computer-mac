#### Description

Read the current dialog, buttons and fields. Read the dialog and its available buttons. The dialog field is null when no dialog is open.

#### Usage

```bash
aux4 computer mac dialog read [--app <value>]
```

- `--app`  App to check: name or bundle id (default: the frontmost app, then system alerts).

#### Example

```bash
aux4 computer mac dialog read --app Editor
```

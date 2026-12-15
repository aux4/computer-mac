#### Description

Returns the current clipboard text with no side effects — doesn't change the clipboard and doesn't send
any keystroke. Returns an empty string if the clipboard has no text content.

#### Usage

```bash
aux4 computer mac clipboard read
```

#### Example

```bash
aux4 computer mac clipboard read
```

```json
{"text":"hello"}
```

- `--output`  Destination .png or UTF-8 file.

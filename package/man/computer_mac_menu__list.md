#### Description

List the menu bar and its items. List the menu bar without activating a menu item. Use `menu click` to choose an item.

#### Usage

```bash
aux4 computer mac menu list [--app <value>] [--depth <value>]
```

- `--app`  App whose menu bar to use: name or bundle id (default: the frontmost app).
- `--depth`  Menu levels to list: 1 = menu titles, 2 = their items (default), 3+ = submenus.

#### Example

```bash
aux4 computer mac menu list --app Editor --depth 2
```

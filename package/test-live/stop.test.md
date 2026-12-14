# Live: action log and the stop switch (Calculator.app)

Checks that prior live-test commands were recorded in the action log, then the stop switch:
input is refused while stopped, read-only commands keep working, and resume restores input.

```timeout
15000
```

```beforeAll
aux4 computer mac app open Calculator > /dev/null
sleep 1
```

```afterAll
aux4 computer mac resume > /dev/null 2>&1 || true
aux4 computer mac app quit Calculator --force true > /dev/null 2>&1 || true
```

## action log

Test files run alphabetically (annotate, calculator, dialog, editor, menu, ocr, stop, window), so
only commands from files before this one are guaranteed to be in the log yet.

### should have logged commands from earlier live tests

```execute
aux4 computer mac log --limit 200 | jq -c '[.entries[].command] as $c | {menu: ($c | index("menu click") != null), select: ($c | index("element select") != null), set: ($c | index("element set") != null), dialog: ($c | index("dialog click") != null), open: ($c | index("app open") != null), quit: ($c | index("app quit") != null)}'
```

```expect
{"menu":true,"select":true,"set":true,"dialog":true,"open":true,"quit":true}
```

## stop switch

### should stop and refuse further input

```execute
aux4 computer mac stop | jq -c '.stopped'
```

```expect
true
```

### should refuse a click while stopped

```execute
aux4 computer mac mouse click --x 5 --y 5 --app Calculator
```

```error:partial
*?
```

### should still allow a read-only command while stopped

```execute
aux4 computer mac state --format json --app Calculator --depth 0 | jq -c '.app.name'
```

```expect
"Calculator"
```

### should resume and allow input again

```execute
aux4 computer mac resume | jq -c '.stopped'
aux4 computer mac menu click --app Calculator --path "View > Basic" --mode background | jq -c '.mode'
```

```expect:partial
false
"background"
```

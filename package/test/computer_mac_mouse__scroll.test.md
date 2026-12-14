# aux4 computer mac mouse scroll

## without accessibility permission

### should error with guidance, never a silent no-op

```execute
AUX4_COMPUTER_MAC_DENY_PERMISSIONS=1 aux4 computer mac mouse scroll --dy=-100
```

```error:partial
Accessibility permission not granted*?
```

## mode decision (dry run, never touches the screen)

### should scroll in the background by default

```execute
AUX4_COMPUTER_MAC_DRY_RUN=1 aux4 computer mac mouse scroll --dy=-200 --app TextEdit
```

```expect:json
{
  "app": "TextEdit",
  "dryRun": true,
  "dx": 0,
  "dy": -200,
  "mode": "background"
}
```

### should error instead of falling back with --mode background

```execute
AUX4_COMPUTER_MAC_DRY_RUN=1 AUX4_COMPUTER_MAC_SIMULATE_BACKGROUND=unavailable aux4 computer mac mouse scroll --dy=-200 --mode background
```

```error:partial
Background mode not possible for scroll*?
```

## scroll at the pointer

### should scroll down by default

```execute
AUX4_COMPUTER_DRY_RUN=1 aux4 computer mac mouse scroll --format json | jq -c '{dy, mode}'
```

```expect:json
{
  "dy": -200,
  "mode": "foreground"
}
```

### should scroll up by the requested distance

```execute
AUX4_COMPUTER_DRY_RUN=1 aux4 computer mac mouse scroll --format json --direction up --dy 350 | jq -c '{dy, mode}'
```

```expect:json
{
  "dy": 350,
  "mode": "foreground"
}
```

### should keep horizontal scrolling horizontal

```execute
AUX4_COMPUTER_DRY_RUN=1 aux4 computer mac mouse scroll --format json --dx 50 | jq -c '{dy, mode}'
```

```expect:json
{
  "dy": 0,
  "mode": "foreground"
}
```

# aux4 computer mac mouse scroll

## should route scroll to the platform in dry-run mode

```execute
AUX4_COMPUTER_DRY_RUN=1 aux4 computer mac mouse scroll up | jq '.dy == 200 and .mode == "foreground"'
```

```expect
true
```

## should default to down under the pointer

```execute
AUX4_COMPUTER_DRY_RUN=1 aux4 computer mac mouse scroll | jq '.dy == -200 and .mode == "foreground"'
```

```expect
true
```

# aux4 computer mac mouse drag

## without accessibility permission

### should error with guidance, never a silent no-op

```execute
AUX4_COMPUTER_MAC_DENY_PERMISSIONS=1 aux4 computer mac mouse drag --x 100 --y 100 --toX 200 --toY 200
```

```error:partial
Accessibility permission not granted*?
```

## mode

### should always report foreground

```execute
AUX4_COMPUTER_MAC_DRY_RUN=1 aux4 computer mac mouse drag --x 10 --y 20 --toX 30 --toY 40
```

```expect:json
{
  "from": {
    "x": 10,
    "y": 20
  },
  "mode": "foreground",
  "to": {
    "x": 30,
    "y": 40
  }
}
```

# aux4 computer mac mouse drag

## should route drag to the platform in dry-run mode

```execute
AUX4_COMPUTER_DRY_RUN=1 aux4 computer mac mouse drag --x 10 --y 20 --toX 100 --toY 200 | jq '.from.x == 10 and .from.y == 20 and .to.x == 100 and .to.y == 200'
```

```expect
true
```

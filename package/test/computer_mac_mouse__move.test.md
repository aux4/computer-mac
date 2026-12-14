# aux4 computer mac mouse move

## without accessibility permission

### should error with guidance, never a silent no-op

```execute
AUX4_COMPUTER_MAC_DENY_PERMISSIONS=1 aux4 computer mac mouse move --x 100 --y 100
```

```error:partial
Accessibility permission not granted*?
```

## mode

### should always report foreground

```execute
AUX4_COMPUTER_MAC_DRY_RUN=1 aux4 computer mac mouse move --x 10 --y 20
```

```expect:json
{
  "mode": "foreground",
  "x": 10,
  "y": 20
}
```

# aux4 computer mac mouse move

## should route move to the platform in dry-run mode

```execute
AUX4_COMPUTER_DRY_RUN=1 aux4 computer mac mouse move --x 100 --y 200 | jq '.x == 100 and .y == 200 and .mode == "foreground"'
```

```expect
true
```

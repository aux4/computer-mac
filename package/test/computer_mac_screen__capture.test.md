# aux4 computer mac screen capture

## without screen recording permission

### should error with guidance, never a silent no-op

```execute
AUX4_COMPUTER_MAC_DENY_PERMISSIONS=1 aux4 computer mac screen capture
```

```error:partial
Screen Recording permission not granted*?
```

## app not running

### should error clearly

```execute
aux4 computer mac screen capture --app "ThisAppDoesNotExist12345"
```

```error
{"error":"App not running: ThisAppDoesNotExist12345"}
```

## annotate

### should reject an invalid --annotate

```execute
aux4 computer mac screen capture --annotate maybe
```

```error
{"error":"Invalid --annotate 'maybe': use true or false"}
```

### should reject invalid --roles

```execute
aux4 computer mac screen capture --annotate true --roles buttons
```

```error
{"error":"Invalid --roles 'buttons': use actionable or all"}
```

### should reject a non-positive --limit

```execute
aux4 computer mac screen capture --annotate true --limit 0
```

```error
{"error":"Invalid --limit '0': use a positive number"}
```

### should need Accessibility to read the elements

```execute
AUX4_COMPUTER_MAC_DENY_PERMISSIONS=1 aux4 computer mac screen capture --annotate true
```

```error:partial
Accessibility permission not granted*?
```


## region and clipboard

### should reject an empty rectangle

```execute
aux4 computer mac screen capture --region 0,0,0,10
```

```error:partial
Invalid --region*?
```

### should plan a clipboard capture without writing

```execute
AUX4_COMPUTER_DRY_RUN=1 aux4 computer mac screen capture --clipboard true --region 10,20,30,40
```

```expect:json
{
  "clipboard": true,
  "dryRun": true
}
```

### should block clipboard changes while stopped

```execute
AUX4_COMPUTER_STOP=1 aux4 computer mac screen capture --clipboard true 2>&1 | jq .stopped
```

```expect
true
```

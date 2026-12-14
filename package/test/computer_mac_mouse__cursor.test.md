# aux4 computer mac mouse cursor

## reading cursor position

### should return numeric x and y

```execute
aux4 computer mac mouse cursor | jq '(.x | type) == "number" and (.y | type) == "number"'
```

```expect
true
```

# aux4 computer mac mouse cursor

## should show help for cursor

```execute
aux4 computer mac mouse cursor --help | head -n 1
```

```expect
cursor
```

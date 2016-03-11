# builtin

## log

Prints to command window

Example: 
```json
[ ["log"], "what to print" ]
```

Example printing var/global:
```json
[ ["log"], ["var/global", "variablename"] ]
```

## read

Reads from command window

Example without prompt:
```json
[ ["read"], "variable" ]
```

Example with prompt:
```json
[ ["read"], "prompt", "variable" ]
```

## var

Sets/updates a variable

Example:
```json
[ ["var"], "variable", "content" ]
```
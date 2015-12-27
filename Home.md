# Parameter reference
```
"source.parameter.path"
```

# Expressions
## Match value
`[parameter reference token] == [string literal]`

Example:
```
"payload.user.name" == "adnanh"
```

## Match regex rule
`[parameter reference token] ~= [regex string literal]`

Example:
```
"payload.user.name" ~= "[0-9A-Za-z]+"
```

## Match payload hash - SHA1 
`[parameter reference token] == sha1("payload", [secret string literal])`

Example:
```
"header.X-Hub-Signature" == sha1("payload", "mysecret")
```

# Logical operators
## Not
`!([expression])`

Example:
```
!("header.X-Hub-Signature" ~= ".{32}")
```

## And
`[expression] && [expression] [... && [expression]]`

## Or
`[expression] || [expression] [... || [expression]]`

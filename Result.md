# Result
Represents either an ```Ok``` with underlying value ```T``` or ```Err``` with underlying value ```E```. Like with ```Option```, all
behavior should act as close to possible as it does in Rust's implementation.

## Instantiation
```
var ok = Result<int, string>.Ok(5);
var err = Result<int, string>.Err("Error!");
```

## Checking the underlying value
```

```

## Unwrapping - Returning the underlying value

## Mapping - Performing transformations
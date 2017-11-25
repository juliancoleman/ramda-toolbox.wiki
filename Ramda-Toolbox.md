> ### `Boolean`
> > `coerceBoolean`
>
> ### `Function`
>
> ### `List`
> > `indexByKey`
>
> ### `Logic`
>
> ### `Math`
>
> ### `Object`
> > `assocByKey`
>
> ### `Predicate`
>
> ### `Relation`
>
> ### `String`

# Boolean

### coerceBoolean
`String -> Boolean`

Attempts to coerce a string bool into an actual bool. This only coerces the strings "true" and "false", and leaves other inputs alone to their original data type.

```js
coerceBoolean("true");           // => true
coerceBoolean("false");          // => false
coerceBoolean(0);                // => 0
coerceBoolean("something else"); // => "something else"
```

# Function

# List

### indexByKey

# Logic

# Math

# Object

### assocByKey

# Predicate

# Relation

# String
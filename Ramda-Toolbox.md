# Table of Contents

> ### [Function](#function-1)
> > `coerceBoolean`
> >
> > `coerceString`
> >
> > `createMask`
>
> ### [List](#list-1)
> > `filterByKey`
> >
> > `getRange`
> >
> > `indexByKey`
> >
> > `rejectByKey`
>
> ### [Logic](#logic-1)
> > `filterInt`
> >
> > `hexToRgb`
>
> ### [Math](#math-1)
> > `bitwiseAnd`
> >
> > `bitwiseLeftShift`
> >
> > `bitwiseNot`
> >
> > `bitwiseOr`
> >
> > `bitwiseSPRightShift`
> >
> > `bitwiseXor`
> >
> > `bitwiseZFRightShift`
> >
> > `mask`
>
> ### [Object](#object-1)
> > `assocByKey`
>
> ### [Predicate](#predicate-1)
> > `btoi`
> >
> > `localeCompare`
>
> ### [Relation](#relation-1)
> > `fullJoin`
> >
> > `innerJoin`
> >
> > `leftJoin`
> >
> > `outerJoin`
> >
> > `rightJoin`
>
> ### [String](#string-1)
> > `camelize`
> >
> > `capitalize`
> >
> > `clean`
> >
> > `decapitalize`
> >
> > `escape`
> >
> > `kebabize`
> >
> > `normalize`
> >
> > `pascalize`
> >
> > `snakeize`
> >
> > `splitLines`
> >
> > `titleize`
> >
> > `unescape`
>

# Function

### coerceBoolean

`String -> Boolean`

Attempts to coerce a string bool into an actual bool. This only coerces the strings "true", "false", 0, and 1, and leaves other inputs alone to their original data type.

```js
RT.coerceBoolean("true");           // => true
RT.coerceBoolean("false");          // => false
RT.coerceBoolean(1);                // => true
RT.coerceBoolean(0);                // => false
RT.coerceBoolean("something else"); // => "something else"
```

### coerceString

`Any -> String`

Attempts to coerce a value to a string, ignoring `null` or `undefined` inputs. Any number beginning with `0` that isn't followed by an `8` or a `9` will throw a `SyntaxError: Unexpected number`.

```js
RT.coerceString(0123456); // => SyntaxError: Unexpected number
RT.coerceString(null);    // => null
RT.coerceString(1248);    // => "1248"
```

### createMask

`Boolean[b1, ..., b32] -> Number`

Creates a mask from an array of boolean values. Max size can be 32 values, as JavaScript integers are 32-bit signed.

```js
RT.createMask([true, true, false, true]);
// => 13 (00000000000000000000000000001101)
```

# List

### filterByKey

`(String s, Array | Object) -> Array | Object`

Returns a new array or object (depending on the input), filtered by `R.has`.

```js
const arr = [
  {
    "id": 1,
    "subscribed": true,
    "first_name": "Julian",
    "last_name": "Coleman",
  },
  {
    "id": 2,
    "first_name": "Edward",
    "last_name": "Bramanti",
  },
];

RT.filterByKey("subscribed", arr);
// => [{ id: 1, subscribed: true, first_name: "Julian", last_name: "Coleman" }]
```

### getRange

`Number[] -> Number[]`

Returns a new array with only the min and max values of an array.

```js
RT.getRange([-1, -4, 4, 1]); // => [-4, 4]
```

### indexByKey

`String k1 -> [{ k1: v1, k2:v2 }] -> { v1: { k2: v2 } }`

A curried function that transforms an array of objects into an object of objects, where the key is the key specified and the value is the rest of the object. The function will return a new object and will not mutate or destroy the original array.

```js
const Promise = require("bluebird");

const { getUsers } = require("./path/to/api");

Promise.method(async () => {
  const indexById = RT.indexByKey("id");
  const users = await getUsers();

  /*
  Example `users`

  [ { "id": 1,
      "first_name": "Julian",
      "last_name": "Coleman",
      "email_address": "julian@email.com" },
    { "id": 2,
      "first_name": "Edward",
      "last_name": "Bramanti",
      "email_address": "edward@email.com" } ]
  */

  if (!users) {
    throw new Error("Unable to retrieve users");
  }

  return indexById(users);

})();

/*
results in the following output

  { "1": { "first_name": "Julian",
           "last_name": "Coleman",
           "email_address": "julian@email.com"
         },
    "2": { "first_name": "Edward",
           "last_name": "Bramanti",
           "email_address": "edward@email.com" } }
*/
```

### rejectByKey

`Array | Object -> Array | Object`

Returns a new array or object (depending on the input), rejecting by `R.has`.

```js
const arr = [
  {
    "id": 1,
    "subscribed": true,
    "first_name": "Julian",
    "last_name": "Coleman",
  },
  {
    "id": 2,
    "first_name": "Edward",
    "last_name": "Bramanti",
  },
];

RT.rejectByKey("subscribed", arr);
// => [{ id: 2, first_name: "Edward", last_name: "Bramanti" }]
```

# Logic

### filterInt

`String -> Number | NaN`

It is sometimes useful to have a stricter way to parse int values.

```js
RT.filterInt('421');              // 421
RT.filterInt('-421');             // -421
RT.filterInt('+421');             // 421
RT.filterInt('Infinity');         // Infinity
RT.filterInt('421e+0');           // NaN
RT.filterInt('421hop');           // NaN
RT.filterInt('hop1.61803398875'); // NaN
RT.filterInt('1.61803398875');    // NaN
```

### hexToRgb

`String -> Object`

Takes in a 6-digit hex code (without the `#`), and returns an object with the RGB values. Makes use of the provided `bitwise` functions.

```js
RT.hexToRgb("ff0000"); // => { red: 255, blue: 0, green: 0 }
```

# Math

### bitwiseAnd

`(Number b, Number a) -> Number`

Returns the result of `a & b`. The arguments are backwards for currying purposes.

### bitwiseLeftShift

`(Number b, Number a) -> Number`

Returns the result of `a << b`. The arguments are backwards for currying purposes.

### bitwiseNot

`Number a -> Number`

Returns the result of `~a`.

### bitwiseOr

`(Number b, Number a) -> Number`

Returns the result of `a | b`. The arguments are backwards for currying purposes.

### bitwiseSPRightShift

`(Number b, Number a) -> Number`

Returns the result of `a >> b`. The arguments are backwards for currying purposes.

### bitwiseXor

`(Number b, Number a) -> Number`

Returns the result of `a ^ b`. The arguments are backwards for currying purposes.

### bitwiseZFRightShift

`(Number b, Number a) -> Number`

Returns the result of `a >>> b`. The arguments are backwards for currying purposes.

### mask

`Number -> Number`

Returns the result of performing `bitwiseAnd(0xff)` on a number.

# Object

### assocByKey

`String k1 -> { v1: { k2: v2 } } -> [{ k1: v1, k2:v2 }]`

A curried function that transforms an object of objects into an array of objects, where the key becomes a property of that object. The function will return a new array and will not mutate or destroy the original object.

```js
const Promise = require("bluebird");

const { getUsers } = require("./path/to/api");

Promise.method(async () => {
  const assocById = RT.assocByKey("id");
  const users = await getUsers();

  /*
  Example `users`

    { "1": { "first_name": "Julian",
              "last_name": "Coleman",
              "email_address": "julcol03@gmail.com"
            },
      "2": { "first_name": "Bob",
              "last_name": "Sagget",
              "email_address": "bob@sagget.com" } }
  */

  if (!users) {
    throw new Error("Unable to retrieve users");
  }

  return assocById(users);

})();

/*
results in the following output

[ { "id": 1,
    "first_name": "Julian",
    "last_name": "Coleman",
    "email_address": "julcol03@gmail.com" },
  { "id": 2,
    "first_name": "Bob",
    "last_name": "Sagget",
    "email_address": "bob@sagget.com" } ]
*/
```

# Predicate

### btoi

`Boolean[] | { k: v } -> Number[]`

_unprotected_

### localeCompare

`String -> Number`

An `R.sort` predicate that returns a new array of strings or object with the values sorted ascending.

# Relation

### fullJoin

`([Object] t1, [Object] t2, String pk, String fk) -> [Object] t3`

### innerJoin

`([Object] t1, [Object] t2, String pk, String fk) -> [Object] t`

### leftJoin

`([Object] t1, [Object] t2, String pk, String fk) -> [Object] t1`

### outerJoin

`([Object] t1, [Object] t2, String pk, String fk) -> [Object] t3`

### rightJoin

`([Object] t1, [Object] t2, String pk, String fk) -> [Object] t2`

# String

### camelize

`String -> String`

Returns a new string, converting `camelCase`, `PascalCase`, `kebab-case`, `snake_case`, lowercase (with spaces), uppercase (with spaces), and titlecase (with spaces) into `camelCase`.

```js
RT.camelize("mozTransform"),   // camelCase
RT.camelize("MozTransform"),   // PascalCase
RT.camelize("-moz-transform"), // kebab-case
RT.camelize("moz_transform"),  // snake-case
RT.camelize("moz transform"),  // lowercase
RT.camelize("moztransform"),   // lowercase (no spaces)
RT.camelize("MOZ TRANSFORM"),  // uppercase
RT.camelize("Moz Transform"),  // titlecase

// => all return "mozTransform", except for `lowercase/uppercase (no spaces)`
```

### capitalize

`String -> String`

Returns a new string with the first alphabetic (non-numeric or special) character capitalized. This function disregards the case for other characters and only capitalizes the first character. To force the rest of the string to be lowercase, check out `normalize`.

```js
RT.capitalize("this is capitalized.");
// => "This is capitalized."

RT.capitalize("i DON'T KNOW WHAT WE'RE YELLING ABOUT");
// => "I DON'T KNOW WHAT WE'RE YELLING ABOUT"
```

### clean

`String -> String`

Returns a new string with trimmed left and right-hand whitespace and repeating spaces and tabs replaced by a single space.

```js
RT.clean("   clean   \t       this  ");

// => "clean this"
```

### decapitalize

`String -> String`

Returns a new string with the first alphabetic (non-numeric or special) character as lowercase. This function disregards the case for other characters and only makes the first character lowercase. To force the rest of the string to be lowercase, simply use `R.toLower`, or `String.prototype.toLowerCase();`.

```js
RT.decapitalize("I");            // => "i"
RT.decapitalize("Hello, World"); // => "hello, World"
```

### escape

`String -> String`

Returns a new string with HTML entities escaped, without the use of the `Document` object.

```js
RT.escape("<h1>This is a header</h1>");
// => "&lt;h1&gt;This is a header&lt;/h1&gt;"
```

### kebabize

`String -> String`

Returns a new string, converting `camelCase`, `PascalCase`, `kebab-case`, `snake_case`, lowercase (with spaces), uppercase (with spaces), and titlecase (with spaces) into `kebab-case`.

```js
RT.kebabize("mozTransform"),   // camelCase
RT.kebabize("MozTransform"),   // PascalCase
RT.kebabize("-moz-transform"), // kebab-case
RT.kebabize("moz_transform"),  // snake_case
RT.kebabize("moz transform"),  // lowercase
RT.kebabize("moztransform"),   // lowercase (no spaces)
RT.kebabize("MOZ TRANSFORM"),  // uppercase
RT.kebabize("Moz Transform"),  // titlecase

// => all return "moz-transform", except for `lowercase/uppercase (no spaces)`
```

### normalize

`String -> String`

Returns a new string where the first alphabetic (non-numeric or special) character is capitalized, and the remainder of the string is lowercase. All initial characters preceding a sentence-ending punctuation mark are also capitalized.

```js
RT.normalize("i AM NORMALIZED.");
// => "I am normalized."

RT.normalize("i too am normalized. i also have a second sentence.");
// => "I too am normalized. I also have a second sentence."
```

### pascalize

`String -> String`

Returns a new string, converting `camelCase`, `PascalCase`, `kebab-case`, `snake_case`, lowercase (with spaces), uppercase (with spaces), and titlecase (with spaces) into `PascalCase`.

```js
RT.pascalize("mozTransform"),   // camelCase
RT.pascalize("MozTransform"),   // PascalCase
RT.pascalize("-moz-transform"), // kebab-case
RT.pascalize("moz_transform"),  // snake_case
RT.pascalize("moz transform"),  // lowercase
RT.pascalize("moztransform"),   // lowercase (no spaces)
RT.pascalize("MOZ TRANSFORM"),  // uppercase
RT.pascalize("Moz Transform"),  // titlecase

// => all return "MozTransform", except for `lowercase/uppercase (no spaces)`
```

### snakeize

`String -> String`

Returns a new string, converting `camelCase`, `PascalCase`, `kebab-case`, `snake_case`, lowercase (with spaces), uppercase (with spaces), and titlecase (with spaces) into `snake_case`.

```js
RT.snakeize("mozTransform"),   // camelCase
RT.snakeize("MozTransform"),   // PascalCase
RT.snakeize("-moz-transform"), // kebab-case
RT.snakeize("moz_transform"),  // snake_case
RT.snakeize("moz transform"),  // lowercase
RT.snakeize("moztransform"),   // lowercase (no spaces)
RT.snakeize("MOZ TRANSFORM"),  // uppercase
RT.snakeize("Moz Transform"),  // titlecase

// => all return "moz_transform", except for `lowercase/uppercase (no spaces)`
```

### splitLines

`String -> String[]`

Returns an array of strings, split at the newline (`\n`) character.

```js
RT.splitLines("hello\nworld"); // => ["hello", "world"]
```

### titleize

`String -> String`

Formats a string to be Jaden-Smith-esque. The returned result will be `normalize`d.

```js
RT.titleize("I talk like Jaden Smith."); // => "I Talk Like Jaden Smith."
RT.titleize("uSeFuL fOr BoOk TiTlEs");   // => "Useful For Book Titles"
``` 

### unescape

`String -> String`

Returns a new string with escaped HTML entities unescaped, without the use of the `Document` object.

```js
RT.unescape("&lt;h1&gt;This is a header&lt;/h1&gt;");
// => "<h1>This is a header</h1>"
```
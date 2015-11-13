The builtin Apep combinators all automatically convert non-generator arguments into generators values. This allows for more expressive grammars.

```js
// Same behavior as in the README
const tvHackerQuip = pep.declare(() =>
    pep.seq(exlaimation, ' ',
        pep.choice(
            ['The ', subject, " is ", somethingBad, "!"],
            [evilDoer, ' ', doingSomthingBad, " the ", target, "!"])));

```

Note how `' '` and other string literals are not generator. Also, Javascript arrays are shorthand for `pep.seq`.

## What gets Wrapped?
When evaluating an argument, Apep uses the following mapping:

* Generators are passed through unmodified. You can yield a generator itself with `pep.lit(generator)` or force one to be converted to a string with `pep.str(generator)`.
* Arrays are converted to `pep.seq(...)`.
* `undefined` triggers an exception. This is almost always a sign that something is wrong with your grammar. If you want to yield an `undefined` value, use `pep.lit(undefined)`, or `pep.str(undefined)` if you want the string representation of `undefined`.
* Any remaining values are passed to `pep.str(...)`. This includes numbers, strings, objects, booleans, null, functions, and every other class of Javascript object except for `undefined`.

## What wraps things?
All the builtin Apep generators wrap all of their arguments.
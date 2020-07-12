# On types for json

Derived from the json syntax [in the
spec](http://www.ecma-international.org/publications/files/ECMA-ST/ECMA-404.pdf),
we can (and how usually libraries do it afaik) think about describing all
possible json values in the following way<span
id="a1">[<sup>1</sup>](#1)</span>:

```haskell
data Value = Object (HashMap Text Value)
           | Array (Vector Value)
           | String Text
           | Number Scientific
           | Bool Bool
           | Null
```

In english, a _json value_ is either a _json object_ (string keys to _json
values_) a _json array_ (list of _json values_), a string, a number, a boolean
or null.

## Syntax :handshake: ADTs

It is no coincidence that the data type definition of json given matches exactly
(minus details of encoding) to the grammar that defines json. Syntax is
_structure_ and grammars represent structure. Algebraic Data Types **also**
represent structure.

## A bit personal prelude

I find json to be extremely elegant and powerful, Since you can describe almost
every structure without too much hassle. I won't extend on this, but instead
talk about the things I think json doesn't let you express really well:

- **Sets** Among fundamental structures, I would argue set is almost a required
  one (List and Maps being the other ones). There are at least two ways I know
  of expressing sets (unordered and unique elements) with json:

1. As list. Probably the most common one, e.g. user ids: `[1431, 4325, 543431]`
   This doesn't really capture the semantic intention we might want to convey,
   as elements can be repeated and an order is falsely imposed & implied.
2. As map from key to `()` e.g. to true or to null. e.g. user ids: `{"1431" : null, "4325": null, "543431": null}` I haven't really seen this way to encode
   them in the wild, maybe because it is heavier, implicit, and only works for
   "stringable" things; but at least it get some semantic support from json
   itself.

- **Enums or Sum types** _(or alternatives or unions or whatever you prefer to
  call it)_ Any non-trivial system using json eventually starts to demand values
  that need more than just true or false, but not as infinite as strings or
  numbers. e.g. in vscode configuration there is `window.menuBarVisibility: "default"`, but it can also be `"visible"`, `"toggle"`, `"hidden"` or
  `"compact"`, but it should not be _anything_ else. This usually goes even
  further to json objects, e.g. you can expect both of this as results of something: `{"status": "ok", "data": 1}` and `{"status": "error", "err": "something went wrong"}`.
  Just an entertaining thought: json itself is in some way a recursive sum type
  !

I'm being unfair and picky against json, The spec itself says that it isn't a
_complete_ data interchange format, since meaningful data interchange requires a
semantic agreement. But that doesn't mean it doesn't convey _any_ semantic info,
if we find `true` in there, we know that the other possible value is `false`,
also if maps can have duplicated keys is [a
topic](https://stackoverflow.com/a/23195243/7343224), Also the `null` value
permeates the rest of the types.

Overall I find this flexibility positive and appealing ! json can be just the
substrate over which formats can be created by attaching some semantics to it.
The thing we just did (and almost everyone does) for sets and enums is a good
example of that. Most things are really simple to express, and the ones that
aren't simple to express are not impossible to do so.

## Back to types

One of the views I find the most useful for thinking about _types_ is as sets of
possible **values**. `Bool` can only be `true` or `false`, `Nat` can't be
negative, etc. In this case, we use a `Value` type to express (read: constrain)
what it means to be a _Json Value_, anything outside this is not a Json Value.
Similarly we can think of types as _"collapsing"_<span
id="a2">[<sup>2</sup>](#2)</span> information. `"a"` and `"abc"` are different
values of `String`, but have the same type. We can see that clearly when trying
to create a type system for json. One such type can be:

```haskell
data Type = TObject (HashMap Text Type)
          | TArray Type
          | TString
          | TNumber
          | TBool
          | TNull
```

In english, a _json type_ is either a _json object type_ (string keys to _json
types_) a _json array_ contains a type which is the type of it's elements, a
string, a number, a boolean or null.

Upon closer inspection, we notice a subtle mistake, we _collapsed_ too much
information in the case of json arrays ! `["abc", 14]` is a valid _json value_
(json arrays can have mixed types, there is no syntax to prevent that !) but it
has no corresponding _json type_. We can "fix" it by replacing `TArray Type` with `TArray (Vector Type)`, making
this complete. But this creates a problem we didn't have before: are values `[1, 2]` and `[3, 4, 5]` the same type? before, they were both type `[TNumber]`, but now one is `[TNumber, TNumber]` and the other is `[TNumber, TNumber, TNumber]` therefore
they are not equal. This is demotivating and points at something bigger underlying this, depending
on our use cases, we might prefer different ways to collapse information such as
it has some properties we want.

There is a similar case with json objects. sometimes, they are used to represent
records with well defined keys and their types, but sometimes they are used as
maps from string to the same type, e.g. a `Map TString` could look like this:

```json
{
  "Chicago": "Los Angeles",
  "Seattle": "New York"
}
```

To conclude we can think about all this possible types as a gradient, on one
end, you have a single type `JSON` that gives you no information about the
value, it is totally collapsed, while on the other end you have our initial
definition of json values, that is every value has a single type for itself, and
there is no collapsing at all. The sweetspots is something in between.

## Why this matters for jsyn

`jsyn` works, by using this type information to synthesize a program that
converts between two json values. As an example, suppose we have as input
`{"age": 14, "name": "Juan"}`, and output `14`. `jsyn` begins by knowing that the
program must be a function `{"age": TNumber, "name": TString} -> TNumber`, it
builds combinations of functions that correspond to this signature and checks
for [extensional equality](https://en.wikipedia.org/wiki/Extensionality) between
the synthesized function and the hidden "desired" function. If a solution is
found, that function is returned.

Without the type information, it would be really hard to enumerate the programs
that fits in and we would try a lot of programs that are honestly absurd.
Consequently, improvements to the expressiveness of the jsyn's
type system for json, will improve it's ability to synthesize programs ! for
example if we encoded the length of lists in the type, and we gave as input:
`[1]` and `[2, 3]` and as output `[1, 2, 3]`, jsyn task would be to synthesize a
function `(TVector Int 1, TVector Int 2) -> (TVector Int 3)`, a dependently
typed `concat` function has type: `(TVector a n, TVector a m) -> TVector a (n+m)` which is exactly the function that jsyn is looking for!

## Footnotes

<span id="1"></span> While json the _text format_ is practically infinite, in
our representation of concrete values since they are always finite (although
arbitrarily large) we can use vectors and hashmaps. [⏎](#a1)<br> <span
id="2"></span>or abstracting, but the word collapse is less loaded
:p[⏎](#a2)<br>

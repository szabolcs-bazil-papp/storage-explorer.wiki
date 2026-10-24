# Getting Started

ArcScript is a query DSL written atop Groovy to aid in introspecting smartbit4all storages by
enabling you to write declarative queries against a given storage instance. The language's
vocabulary borrows heavily from SQL for ease of learning.

Because ArcScript is Groovy under the hood, anything that is legal Groovy (variables, string
interpolation, comments, `//` and `/* */` blocks, numeric literals with underscore separators like
`100_000`) is legal inside an ArcScript file too. The sections below build up the language piece by
piece; the [Syntax details](#syntax-details) section at the end collects everything into formal
syntax diagrams you can use as a reference.

# Basic Syntax by Example

## Instruction Blocks

ArcScript files consist of _instruction blocks_. Blocks start with the instruction's name, and are
delimited by curly brackets:

```groovy
query {}
```

You can specify more than one instruction block in a single script to execute them sequentially:

```groovy
query { /* your first query */ }
query { /* your second query */ }
```

There are currently three kinds of top-level instructions:

- `query {}` lets you query for one or more entries in the storage matching some predicates.
- `index {}` lets you partially index your target storage, which is useful if you need a subset of
  entries available, but indexing the entire storage would be too costly.
- `update {}` is reserved for a future release that will let ArcScript mutate matched entries. It is
  parsed today, but has no effect yet — stick to `query` and `index` for now.

## Queries

### Specifying storage schemae

The simplest query looks something like this:

```groovy
query {
  from 'animals' // specify the storage schema to look for entries
}
```

which simply fetches all entries stored in the `animals` schema. You can specify more than one
schema for your search:

```groovy
query {
  from 'animals', 'stores' // specify more than one schema to target
}
```

In general, you don't need to provide more than one schema (but one schema is mandatory): ArcScript
will load entries from other schemae if it needs them during execution. The `from` command is only
needed to specify where to look for the roots of the query's graph traversal.

### Specifying types

You can specify one or more types to look for using the command `every`:

```groovy
query {
  every 'Dog'     // specify a type to look for...
  from 'animals' // ...and a schema where entries of the above type live
}
```

The above query simply fetches all dogs stored in the `animals` schema. You can specify more types
by listing them separated with a comma:

```groovy
query {
  every 'Dog', 'Cat'
  from 'animals'
}
```

The type's name is generally the **simple name of the class** to which instances of the entries
belong.

If you omit `every` entirely, the query simply targets every type found in the given schema (s):

```groovy
query {
  from 'animals' // fetches every entry, regardless of type
}
```

### Sourcing from a stored list or map

Instead of searching by type, you can source a query directly from the elements of a named,
persisted list or the values of a named, persisted map:

```groovy
query {
  list 'firstTen' // the name of the stored list
  from 'animals' // the schema the list lives in
}
```

```groovy
query {
  map 'byUsername' // the name of the stored map
  from 'animals'
}
```

`every`/`a`/`an` (type-based sourcing), `list` and `map` are mutually exclusive — a single `query`
block may use exactly one of them. Mixing them (e.g. specifying `every` and `list` in the same
block) raises an error.

### Unquoted names: bare words and property paths

Anywhere ArcScript expects a schema name, type name, or property path as a plain string, you may
also write it as a bare, unquoted identifier — ArcScript resolves it the same way it would resolve a
quoted literal:

```groovy
query {
  every Dog, Cat // same as 'Dog', 'Cat'
  from animals   // same as 'animals'
  where { str owner.name is 'John' } // same as 'owner.name'
}
```

This works for `every`, `from`, property paths inside `where`/`yield`/`order`, and more. Dotted
paths (`owner.name`, `a.b.c`) are supported as bare words too — each segment is simply chained onto
the previous one. Quoting is never wrong, so when in doubt (names containing spaces, special
characters, or clashing with Groovy keywords), quote it.

### Simple `where` clauses

Usually, you are not looking for _every single persisted Dog_, but for a subset of them. You can
narrow your search with the `where` block:

```groovy
query {
  every 'Dog'
  from 'animals'
  where { str 'name' is 'Daisy' }
}
```

which will fetch every Dog stored in the `animals` schema, whose name is Daisy. Let's break it down:

- The block starts with the keyword `where`.
- The predicate you want the entries to match is between a pair of curly brackets.
- `str` specifies that the property you are specifying has an **expected type** of `String`.
- `'name'` specifies the **path** to the property the predicate should examine.
- `is` is your **operation**: we are looking for equality.
- `'Daisy'` is your **expected value**.

ArcScript recognises 6 **expected types**: `str` for strings, `num` for any numeric type (floating
point or integral), `bool` for boolean values, `json` for complex types (against which you can match
by specifying a map/JSON literal), `list` for stored lists/collections nested inside an entry
(as opposed to the top-level `list`/`map` sourcing shown above, which targets a *stored collection
itself*), and `time` for date/date-time values (see
[Date and time comparisons](#date-and-time-comparisons)).

Some **operations**, like `is`, `not`, `in`, `is_present` and `is_empty` are available for every
type, while others are exclusive to a given type. For a full list of possible operations, consult
the [Syntax Details](#syntax-details) section!

### Equality, negation, membership

```groovy
query {
  every 'Dog'
  from 'animals'
  where { str 'name' is 'Daisy' }      // equality
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { str 'name' not 'Daisy' }     // negated equality: anything but Daisy
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { num 'age' in (3, 5, 7 ) }       // membership: age is 3, 5 or 7
}
```

### Presence checks

Independent of expected type, you can check whether a property has any value at all, or whether it
is empty:

```groovy
query {
  every Dog
  from animals
  where { str nickname is_present() }
}
```

The `is_present ()` operation will match if the end of the arc is reached and contains a non-null
value.

There are two ways to check nullity: A strong null-check with `is null` and a weak null-check with
`is_empty ()`. The `is null` asserts that the end of the arc is reachable and contains exactly the
special `null` value:

```groovy
query {
  every Dog
  from animals
  where { str nickname is null }
}
```

Whereas `is_empty ()` matches both if the arc is unreachable or has a `null` leaf value:

```groovy
query {
  every Dog
  from animals
  where { str nickname is_empty() }
}
```

The following table summarises what to expect from the three presence check operations available:

<table>
    <tr>
        <th>Object</th>
        <th>Query</th>
        <th>Matches?</th>
    </tr>
    <tr>
        <td rowspan="3"><pre><code>
{
  "id": 2,
  "name": "Foo",
  "meta": { "x": 7 }
}</code></pre>
        </td>
        <td><pre><code>
query {
  from schema
 every type
 where { num meta.x is_present () }
}</code></pre>
        </td>
        <td><strong>Yes</strong></td>
    </tr>
    <tr>
        <td><pre><code>
query {
  from schema
 every type
 where { num meta.x is null }
}</code></pre>
        </td>
        <td>No</td>
    </tr>
    <tr>
        <td><pre><code>
query {
  from schema
 every type
 where { num meta.x is_empty () }
}</code></pre>
        </td>
        <td>No</td>
    </tr>
    <tr>
        <td rowspan="3"><pre><code>
{
"id": 2,
"name": "Foo",
"meta": { "x": null }
}</code></pre>
</td>
<td><pre><code>
query {
from schema
every type
where { num meta.x is_present () }
}</code></pre>
</td>
<td>No</td>
</tr>
<tr>
<td><pre><code>
query {
from schema
every type
where { num meta.x is null }
}</code></pre>
</td>
<td><strong>Yes</strong></td>
</tr>
<tr>
<td><pre><code>
query {
from schema
every type
where { num meta.x is_empty () }
}</code></pre>
</td>
<td><strong>Yes</strong></td>
</tr>
    <tr>
        <td rowspan="3"><pre><code>
{
"id": 2,
"name": "Foo",
"meta": {}
}</code></pre>
</td>
<td><pre><code>
query {
from schema
every type
where { num meta.x is_present () }
}</code></pre>
</td>
<td>No</td>
</tr>
<tr>
<td><pre><code>
query {
from schema
every type
where { num meta.x is null }
}</code></pre>
</td>
<td><strong><em>NO</em></strong></td>
</tr>
<tr>
<td><pre><code>
query {
from schema
every type
where { num meta.x is_empty () }
}</code></pre>
</td>
<td><strong>Yes</strong></td>
</tr>
</table>


### Numeric and string comparisons

`num` and `str` additionally support ordering comparisons and ranges:

```groovy
query {
  every 'Dog'
  from 'animals'
  where { num 'age' is_greater_than 10 }
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { num 'age' is_lesser_than 10 }
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { num 'age' between 2 and 10 } // inclusive range
}
```

`str` supports the same `is_greater_than`/`is_lesser_than`/`between` trio using lexicographic
(`String.compareTo`) ordering, plus a few string-only checks:

```groovy
query {
  every 'Dog'
  from 'animals'
  where { str 'name' contains 'ais' }
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { str 'name' starts_with 'Da' }
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { str 'name' ends_with 'sy' }
}
```

`between` is not supported for `bool`, `json` or `list` typed predicates.

### Date and time comparisons

`time` lets you match properties holding date or date-time values. Literals you write in the script
must be ISO-8601 compliant — a `LocalDate`, a `LocalDateTime`, an `OffsetDateTime`, or a
`ZonedDateTime`, in their respective standard notations:

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' is '2024-01-01' }                    // LocalDate
}
```

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' is '2024-01-01T10:15:30' }            // LocalDateTime
}
```

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' is '2024-01-01T10:15:30+02:00' }      // OffsetDateTime
}
```

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' is '2024-01-01T10:15:30+02:00[Europe/Budapest]' } // ZonedDateTime
}
```

A malformed literals are rejected during parsing your script.

The value stored against the property, on the other hand, is parsed **as leniently as possible**: it
must be a string, and ArcScript tries to read it first as an `OffsetDateTime`, then a
`LocalDateTime`, then a `LocalDate` (a space is also tolerated in place of the `T` separator, e.g.
`'2024-01-01 10:15:30'`). If the stored value isn't a string, or none of the above succeeds, the
property is treated the same as if it were absent: the predicate simply doesn't match.

When comparing two date-times that both carry an offset/zone, ArcScript compares the actual instants
in time they denote (so `'2024-01-01T12:00:00+02:00'` and `'2024-01-01T10:00:00Z'` are considered
equal). Otherwise — whenever either side is a bare `LocalDate`/`LocalDateTime` — the comparison falls
back to local, zone-less date-time semantics.

Besides the universal `is`/`not`/`in`/`is_present`/`is_empty`, `time` supports the same
`is_greater_than`/`is_lesser_than`/`between ... and` trio as `num` and `str`:

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' is_greater_than '2024-01-01' }
}
```

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' is_lesser_than '2024-01-01' }
}
```

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' between '2024-01-01' and '2024-12-31' } // inclusive range
}
```

`time` additionally offers bucketing operations, useful for matching "falls on/in the same ... as"
without having to compute an explicit range yourself:

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' in_the_day_of '2024-01-01' }   // same calendar day
}
```

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' in_the_hour_of '2024-01-01T10:00:00' } // same calendar day and hour
}
```

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' in_the_month_of '2024-01-01' }  // same calendar month and year
}
```

```groovy
query {
  every 'Order'
  from 'shop'
  where { time 'placedAt' in_the_year_of '2024-01-01' }   // same calendar year
}
```

### Matching complex (`json`) properties

Coming soon...

### Complex `where` clauses

You can specify more than one predicate block by joining them with `and`/`or`:

```groovy
query {
  every 'Dog'
  from 'animals'
  where {
    str 'name' is 'Daisy'
  } and {
    num 'age' is_greater_than 10
  }
}
```

which matches Dogs named Daisy and above the age of 10. _Or:_

```groovy
query {
  every 'Dog', 'Cat'
  from 'animals'
  where {
    str 'owner.name' is 'John'
  } or {
    bool 'likesLasagna' is true
  }
}
```

You can chain an arbitrary amount of predicates using the above keywords.

ArcScript evaluates predicates **strictly left-to-right** (so neither `and` nor `or` has a
precedence over the other). As a consequence, during the execution of the above query, dogs and cats
whose owner's name is 'John' won't be checked for their taste about lasagna.

### Expression brackets

To control the flow of predicate evaluation, you may place one or more predicates in **expression
brackets**. Expression brackets open with the token `(expr` (or its shorthand, `(e`) and close with
a single `)`:

```groovy
query {

  every 'Car'
  from 'vehicles'
  where(expr {
    num 'yearProduced' is_lesser_than 2000
  } and {
    num 'mileage' is_lesser_than 100_000
  }
  ) or { num 'yearProduced' is_greater_than 2000 } and(expr {
    bool 'firstOwner' is true
  } or {
    str 'certification' is 'ACCREDITED'
  }
  )

}
```

Expression brackets nest freely, letting you build arbitrarily deep groupings:

```groovy
query {
  every 'User'
  from 'org'
  where(e
    { str 'name' is 'Foo' } and(e { num 'age' is 9 } or { num 'age' is 8 })
  ) or(e
    { str 'name' contains 'Baz' } or { json 'attributes' overlaps { builtIn true } }
  )
}
```

Because `where { ... }` returns the condition it builds, you can also capture it in a variable and
reuse or compose it later:

```groovy
query {
  every 'User'
  from 'org'
  def isInactive = where { bool 'inactive' is true }
  isInactive.or { str 'name' contains 'test' }
}
```

### Predicates over list elements

When a property is itself a list, the `list` expected type lets you assert things about the list's
shape, membership, or its elements:

```groovy
query {
  every 'Dog'
  from 'animals'
  where { list 'toys' has_size 3 }
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { list 'toys' contains 'Bone', 'Ball' } // contains at least these elements
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { list 'toys' contains_exactly 'Bone', 'Ball' } // exactly these, in this order
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { list 'toys' contains_exactly_in_any_order 'Bone', 'Ball' } // exactly these, any order
}
```

To match against the *elements* of the list rather than the list as a whole, use `any_match`,
`all_match` or `none_match` with a nested predicate closure — inside that closure, you are once
again free to use `str`/`num`/`bool`/`json`/`list` to describe what each element must satisfy:

```groovy
query {
  every 'Dog'
  from 'animals'
  where { list 'vaccinations' any_match { str 'name' is 'Rabies' } }
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { list 'vaccinations' all_match { bool 'valid' is true } }
}
```

```groovy
query {
  every 'Dog'
  from 'animals'
  where { list 'vaccinations' none_match { str 'name' is 'Distemper' } }
}
```

`list` also supports the universal operations `is`, `not`, `in`, `is_present` and `is_empty` (useful
for checking whether the list is absent/present), but plain equality (`is`/`not`/`in`) against a
literal list value is not interpreted — prefer the dedicated operations above.

### Sorting results

You can order your results with the `order` block, naming the property (or properties) to sort by
using `by`:

```groovy
query {
  every 'Dog'
  from 'animals'
  order { by 'name' }
}
```

Sort ascending or descending by chaining `.asc()`/`.desc()` (as bare commands) after `by`; ascending
is the default when omitted:

```groovy
query {
  every 'Dog'
  from 'animals'
  order { by 'name' desc }
}
```

You can sort by multiple properties — ties on an earlier key are broken by the next one, in the
order they're declared:

```groovy
query {
  every 'Dog'
  from 'animals'
  order {
    by 'breed' asc
    by 'age' desc
    by 'name' // ascending by default
  }
}
```

A query may contain at most one `order` block, but that block may contain as many `by` entries as
you need. Each property may only be sorted by once.

### Limits

One might not need every possible match, but only a select few: in this case, you can provide an
arbitrary non-negative `limit`:

```groovy
query {
  every 'Dog'
  from 'animals'
  limit 5
}
```

If you only need a limit of `1`, you can use the `a`/`an` shorthand in place of `every`:

```groovy
query {
  a 'Dog'
  from 'animals'
}
```

is equivalent to

```groovy
query {
  every 'Dog'
  from 'animals'
  limit 1
}
```

(`an` is simply an alias for `a` — use whichever reads better: `a 'Dog'`, `an 'Owner'`.)

### Rendering results

Until now, if you executed any query, the result view showed only the `URI`s of the entries which
matched. You can instruct ArcScript to render one or more properties as columns of the result using
`yield`:

```groovy
query {
  every 'Dog', 'Cat'
  from 'animals'
  where {
    str 'owner.name' is 'John'
  } or {
    bool 'likesLasagna' is true
  }

  yield {
    col 'name'
  }
}
```

You can display multiple properties from a single query by providing a comma-delimited list of
properties to `col`:

```groovy
query {
  /* ... */

  yield {
    col 'name', 'age'
  }
}
```

You may also provide an alias of your choice for a rendered column by chaining `as` off a
single-property `col` call:

```groovy
query {
  /* ... */

  yield {
    col 'name' as "Name of animal"
    col 'owner.name' as "Name of owner"
  }
}
```

You can mix single, aliased columns with multi-property calls, and freely use bare (unquoted)
property paths here too:

```groovy
query {
  /* ... */

  yield {
    col name as "Name"
    col owner.name, owner.username
  }
}
```

## Index blocks

An `index {}` block lets you pre-populate the storage's index for a subset of schemas/types, which
is useful when indexing the entire storage up front would be too costly. It takes three independent,
optional commands:

```groovy
index {
  schemas 'animals', 'stores' // which schema(s) to index; all schemas if omitted
  types 'Dog', 'Cat'          // which type(s) to index; all types if omitted
  method FULL                 // the indexing strategy to use
}
```

`method` accepts one of the `IndexingStrategyType` values: `FULL`, `INITIAL`, or `ON_DEMAND`.

## Pragmas

A script may declare interpreter-wide flags with `pragma`, using one of the constants from
`ArcInterpreterFlag`:

```groovy
pragma VERBOSE  // print intermediary processing steps
pragma NO_INDEX // do not consult/build the storage index for this run

query {
  from 'animals'
}
```

# Syntax details

The diagrams below use a loose EBNF: `[ x ]` is optional, `{ x }` repeats zero or more times,
`x | y` is alternation, and `'...'` denotes a literal token. String-typed slots (shown as `string`)
may always be written as a quoted Groovy string literal (`'...'`/`"..."`) **or** as a bare/dotted
identifier (see [Unquoted names](#unquoted-names-bare-words-and-property-paths)).

## Script structure

```
script          ::= { pragmaStmt | instruction }

pragmaStmt      ::= 'pragma' flag
flag            ::= 'VERBOSE' | 'NO_INDEX'

instruction     ::= queryBlock | indexBlock | updateBlock
```

## `query` block

```
queryBlock      ::= 'query' '{' sourceClause [ fromClause ] [ whereClause ]
                       [ orderClause ] [ limitClause ] [ renderClause ] '}'

sourceClause    ::= typeSource | listSource | mapSource | /* empty: every type */
typeSource      ::= ( 'a' | 'an' ) string
                   | 'every' string { ',' string }
listSource      ::= 'list' string
mapSource       ::= 'map' string

fromClause      ::= 'from' string { ',' string }

limitClause     ::= 'limit' integer
```

`'a'`/`'an'` is sugar for `'every' string` plus an implicit `limit 1`. Exactly one of `typeSource`/
`listSource`/`mapSource` may be used per query; omitting `sourceClause` entirely targets every type.

## `where` clause and conditions

```
whereClause     ::= 'where' condition

condition       ::= clause { ( 'and' | 'or' ) ( clause | group ) }
clause          ::= '{' predicate '}'
group           ::= '(' ( 'expr' | 'e' ) clause { ( 'and' | 'or' ) ( clause | group ) } ')'

predicate       ::= typedPredicate { ( 'and' | 'or' ) typedPredicate }
typedPredicate  ::= strPredicate | numPredicate | boolPredicate
                   | jsonPredicate | listPredicate | timePredicate
```

Conditions are evaluated strictly left-to-right; `and`/`or` share one precedence level (no implicit
grouping — use `(expr ...)`/`(e ...)` to force one).

### Typed predicates

```
strPredicate    ::= 'str' string strOp
strOp           ::= commonOp
                   | 'contains' string
                   | 'starts_with' string
                   | 'ends_with' string
                   | 'is_greater_than' string
                   | 'is_lesser_than' string
                   | 'between' string 'and' string

numPredicate    ::= 'num' string numOp
numOp           ::= commonOp
                   | 'is_greater_than' number
                   | 'is_lesser_than' number
                   | 'between' number 'and' number

boolPredicate   ::= 'bool' string boolOp
boolOp          ::= commonOp

jsonPredicate   ::= 'json' string jsonOp
jsonOp          ::= commonOp
                   | 'overlaps' jsonLiteral

listPredicate   ::= 'list' string listOp
listOp          ::= commonOp
                   | 'has_size' integer
                   | 'contains' value { ',' value }
                   | 'contains_exactly' value { ',' value }
                   | 'contains_exactly_in_any_order' value { ',' value }
                   | 'any_match' clause
                   | 'all_match' clause
                   | 'none_match' clause

timePredicate   ::= 'time' string timeOp
timeOp          ::= commonOp
                   | 'is_greater_than' isoString
                   | 'is_lesser_than' isoString
                   | 'between' isoString 'and' isoString
                   | 'in_the_day_of' isoString
                   | 'in_the_hour_of' isoString
                   | 'in_the_month_of' isoString
                   | 'in_the_year_of' isoString

commonOp        ::= 'is' value
                   | 'not' value
                   | 'in' value { ',' value }
                   | 'is_present'
                   | 'is_empty'
```

`value` is a literal appropriate to the predicate's type (string, number, boolean, or a Groovy map
literal for `json`). `jsonLiteral` is a Groovy closure describing a JSON object, e.g.
`{ key value, key2 value2 }`. `isoString` is a string literal holding an ISO-8601 `LocalDate`,
`LocalDateTime`, `OffsetDateTime`, or `ZonedDateTime` — rejected immediately at script-build time if
it isn't. `between` is unsupported for `bool`, `json`, and `list`; literal `is`/`not`/`in` are
likewise not interpreted for `list` — use the dedicated list operations instead.

## `order` block

```
orderClause     ::= 'order' '{' sortKey { sortKey } '}'
sortKey         ::= 'by' string [ ( 'asc' | 'desc' ) ]
```

At most one `order` block per query; each property may appear in at most one `sortKey`. Ascending is
the default direction.

## Rendering results

```
renderClause    ::= yieldBlock | showClause { showClause }   /* showClause is deprecated */

yieldBlock      ::= 'yield' '{' column { column } '}'
column          ::= 'col' string [ 'as' string ] { ',' string }

showClause      ::= 'show' string [ 'as' string ] { ',' string }   /* deprecated */
```

## `index` block

```
indexBlock      ::= 'index' '{' [ schemasClause ] [ typesClause ] [ methodClause ] '}'
schemasClause   ::= 'schemas' string { ',' string }
typesClause     ::= 'types' string { ',' string }
methodClause    ::= 'method' ( 'FULL' | 'INITIAL' | 'ON_DEMAND' )
```

## `update` block

```
updateBlock     ::= 'update' '{' /* reserved for future use; currently has no effect */ '}'
```

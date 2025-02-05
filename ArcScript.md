# Getting Started

ArcScript is a query DSL written atop Groovy to aid in introspecting smartbit4all storages by enabling you to write declarative queries against a given storage instance. The language's vocabulary borrows heavily from SQL for ease of learning.

# Basic Syntax by Example

## Instruction Blocks

ArcScript files consist of _instruction blocks_. Blocks start with instruction's name, and delimited by curly brackets:

```groovy
query {}
```

You can specify more than one instruction block in a single script to execute them sequentially:

```groovy
query { /* your first query */ }
query { /* your second query */ }
```


There are two kinds of instructions currently supported:

- `index {}` blocks let you partially index your target storage, which is useful if you need a subset of entries available, but indexing the entire storage would be too costly.
- `query {}` lets you query for one or more entries in the storage matching some predicates.

## Queries

### Specifying storage schemae

The simplest query looks something like this:

```groovy
query {
  from 'animals' // specify the storage schema to look for entries
}
```

which simply fetches all entries stored in the `animals` schema. You can specify more than one schema for your search:

```groovy
query {
  from 'animals', 'stores' // specify more than one schema to target
}
```

In general, you don't need to provide more than one schema (but one schema is mandatory): ArcScript will load entries from other schemae if it needs them during execution. The `from` command is only needed to specify where to look for the roots of the query's graph traversal.

### Specifying types

You can specify one or more types to look for using the commands `every`:

```groovy
query {
  every 'Dog'     // specify a type to look for...
   from 'animals' // ...and a schema where entries of the above type live
}
```

The above query simply fetches all dogs stored in the `animals` schema. You can specify more types by listing them separated with a comma:

```groovy
query {
  every 'Dog', 'Cat'
   from 'animals'
}
```

The type's name is generally the **simple name of the class* to which instances of the entries belong.

### Simple `where` clauses

Usually, you are not looking for _every single persisted Dog_, but for a subset of them. You can narrow your search with the `where` block:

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

ArcScript recognises 4 + 1 **expected types**: `str` for strings, `num` for any numeric type (floating point or integral), `bool` for boolean values, `json` for complex types (against which you can match by specifying a JSON literal), and an extra: `list` (about which we shall talk later).

Some **operations**, like `is`, `not`, `in`, `is_present` and `is_empty` are available for every type, while others are exclusive to a given type. For a full list of possible operations, consult the the [Syntax Details](#syntax-details) section!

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

ArcScript evaluates predicates **strictly left-to-right** (so neither `and` nor `or` has a precedence over the other). As a consequence, during the execution of the above query, dogs and cat's whose owner's name is 'John' won't be checked for their taste about lasagna.

### Expression brackets

To control the flow of predicate evaluation, you may place one or more of them in **expression brackets**. Expression brackets open with the token `(expr` and close with a single `)`:

```groovy
query {

  every 'Car'
   from 'vehicles'
  where (expr {
      num 'yearProduced' is_lesser_than 2000
    } and {
      num 'mileage' is_lesser_than 100_000
    }
  ) or { num 'yearProduced' is_greater_than 2000 } and (expr {
      bool 'firstOwner' is true
    } or {
      str 'certification' is 'ACCREDITED'
    }
  )

}
```

### Displaying results

Until now, if you executed any query, the result view showed only the `URI`s of the entries which matched. You can instruct ArcScript to "select" one or more properties to present as a result:

```groovy
query {
  every 'Dog', 'Cat'
   from 'animals'
  where { 
    str 'owner.name' is 'John' 
  } or {
    bool 'likesLasagna' is true
  }

  show 'name'
}
```

You can display multiple properties from a single query by providing a comma-delimited list of properties to render:

```groovy
query {
  /* ... */

  show 'name', 'age'
}

You may also provide an alias of your choice for the rendered properties:

```groovy
query {
  /* ... */

  show 'name'       as "Name of animal"
  show 'owner.name' as "Name of owner"
}
```

### Limits

One might not need every possible match, but only a select few: in this case, you can provide an arbitrary non-negative `limit`:

```groovy
query {
  every 'Dog'
   from 'animals'
  limit 5
}
```

If you only need a limit of `1`, you can use the `a(n)` shorthand:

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

### Predicates over list elements

### Rendering list elements

# Syntax details
## Dafny Union-Find-Map data structure
- Implement internally using two maps: `map1: key --> index`, `map2: index --> value`
- see https://www.cs.princeton.edu/courses/archive/spring20/cos226/lectures/15UnionFind.pdf slide 10

### API
- predicate `equal(key1, key2)`: `equal(key1, key2)` means `map1[key1] == map1[key2]`
- `union(key1, key2)`: ensures `equal(key1, key2)` 
- `find(key)`: should return `map2[map1[key]]` 
  - should ensure: `equal(key1, key2) ==> find(key1) == find(key2)`
- `assign(key, value)`: should perform `map2[map1[key]] := value`
  - should ensure `equal(key1, key) ==> find(key1) == value`
- some cardinality operation to get the number of keys


***

## Features to add
- `;` OR operator---can be unfolded
- Integers/natural numbers and arithmetic
  - Need `==`, `!=`, `<`, `>`, `<=`, `>=`, etc
- Strings
  - Need equality/disequality
- Lists
  - Need to support pattern-matching and `map`/`filter` patterns
  - `map`/`filter` require notion of something not being provable.
- Negation---can we restrict negation to only be on primitive predicates on the datatypes?

Preprocessing steps
- Preprocess strings to avoid doing string regex matching in Datalog

Make existing policies more Datalog-friendly



***

## TODOs:
- SLD, general Dafny proof improvements
- Union-find-map
- Look at existing policies—make small test cases for each feature based on them
- Ints/nats — equality, disequality, negation, etc
- Strings, lists (map/filter)
- Performance!







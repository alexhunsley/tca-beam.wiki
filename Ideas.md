# Here be dragons

## Transitive descent thing for deeper hierarchies

Given a very simple text file (or similar depiction in one line of text 😬), could parse it to walk the tree and use the existing HOR builder to build deeper structure, one parent<-->children link at a time:

```
SuperReducer
 SuperReducerPartA
 SuperReducerPartB
  SomethingBReliesOn
  SomethingBAlsoReliesOn
 SuperReducerPartC
  SomethingCReliesOn
ReducerWhichIsSiblingToSuper
```

The existence of children nodes above implies the parent reducer is a higher-order (`Scope` etc).

Leaf nodes are simple reducers. Sibling leaf nodes know nothing about each other.

You might not want to actually create a hierarchy of folders on disk, since modular etc and things might move around. Maybe one folder deep for each reducer, etc.

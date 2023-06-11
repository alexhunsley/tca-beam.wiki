# Here be dragons

## Using --make-hor for generating deep hierarchies

Given a very simple text file, we could parse it to walk the tree and use the existing HOR builder (`--make-hor`) to build the deep structure, one parent-->children link at a time:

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

Leaf nodes are simple reducers. Sibling nodes know nothing about each other.

You might not want to actually create a hierarchy of folders on disk, since modular etc and things might move around. Maybe one folder deep for each reducer, etc.

## Example

Given this tree of reducers:

```
.
├── A
├── B
│   ├── C
│   └── D
│       └── E
└── F
    ├── G
    └── H
```

We generate a list of leaf nodes at the root (just 'A' in this case) and create those as simple reducers.

Then we generate breadth-first list of (node, [child_node]), i.e.:

```
(B, [C, D])
(F, [G, H])
(D, [E])
```

and call existing `make_hor(node, [node])` in project using these, in that breadth-first order.

This will create the correct file contents. It will also however write some nodes (D and G) twice: first as a child with simple reducer contents, then later as a HOR with appropriate contents.

To avoid these double writes, and hence remove the breadth-first requirement (so any write order is ok), we can prefix nodes with e.g. `_` to mean "use this as state/action etc in parent HOR generation but don't generate a file for it as a child reducer". (That is a function we might want in the text tree input file anyway, to allow partial generation of trees when you add a HOR for already existing child node code.)

Which nodes should get prefixed with `_`? We process the above list of `node-->[node]` and prefix every node name in a child list with `_` if it appears anywhere as a parent (HOR). Expressed as a python comprehension, the code is:

```
# takes a [(str, [str])], e.g. [('apple', ['banana', 'apple', 'cherry']), ('banana', ['apple', 'banana', 'cherry'])]
def prepend_matching_elements(data):
    keys = [t[0] for t in data]
    return [(key, [('-' + val) if val in keys else val for val in values]) for key, values in data]
```

## No previews
It’s not worth trying to generate previews (or indeed all previews) in tree gen mode; there are issues with making a store that requires a substore to be passed in.

In fact, review the generation of views generally in tree gen mode. Might make sense for lowest HORs in tree to have views made, but not elsewhere.

# Possibly useful

`.beam` file: use . instead of spaces; text tree as above. `//` is a comment. Any comment after reducer name gets put into the source file.

jinja template editor with preview? Be nice to have cursor also showing on preview at most appropriate place?

http://jinja.quantprogramming.com — limited doc size though.

ChatGPT on flask and nodeJS for live reloading of edited templates:

https://chat.openai.com/c/f828c9d6-17b2-4943-a890-1cfebb620cfe

On webStorm:

https://stackoverflow.com/a/63856165


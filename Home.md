# FunNodes

FunNodes is a library for... managing FunNodes. FunNode (or fn) is a node which processes some data. Library enables to compose such nodes in more complex ones.

## FunNode

A FunNode (fn) is a fundamental concept in a library. It is abstractly treated single-argument function which gets some data as an argument and returns some data: Data -> Data.
"Abstractly treated" means that in reality this function can be something more specific but for use in context of FunNodes it is treated as a "black box" with one input and one output.
"Data" is also treated abstractly but can be anything as long as it obeys some rules described later.

## Composing

FunNodes can be composed to build more complex



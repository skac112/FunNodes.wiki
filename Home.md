# FunNodes

FunNodes is a library for... managing FunNodes. FunNode (or fn) is a node which processes some data. Library enables to compose such nodes in more complex ones.

## FunNode

A FunNode (fn) is a fundamental concept in the library. It is abstractly treated single-argument function which gets some data as an argument and returns some data: Data -> Data.
"Abstractly treated" means that in reality this function can be something more specific but for use in context of FunNodes it is treated as a "black box" with one input and one output.
"Data" is also treated abstractly but can be anything as long as it obeys some rules described later.

## Composing

FunNodes can be composed to build more complex FunNodes. Probably the simplest form of composition is sequencing:

fn = fn1 -> fn2

Of course, the library would be rather useless if it enabled only such simple composition. Many more can be created and they generally use a concept of selective application.

## Selective application

... to be completed.



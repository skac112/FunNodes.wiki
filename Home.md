# FunNodes

FunNodes is a library for... managing FunNodes. FunNode (or fn) is a node which processes some data. Library enables to compose such nodes in more complex ones.

## FunNode

A FunNode (fn) is a fundamental concept in the library. It is abstractly treated single-argument function which gets some input "flux" of data as an argument and returns some "flux": F -> F.

## Composing

FunNodes can be composed to build more complex FunNodes. Probably the simplest form of composition is sequencing:

fn = fn1 -> fn2

Of course, the library would be rather useless if it enabled only such simple composition. Many more can be created and they generally use a concept of selective application.

## Selective application

Selective application is an operation of taking a "part" of a data flux and performing a node operation on. Later, so called merging can be done (more later on this topic). To describe this in detail, we have to mention about flux and operations upon it.

## Flux

Flux is a data which "flows" through nodes - it gets to input and is returned modified on output. To be able to define various ways of node composition, we define two operations on flux:

1. Addition (+):
f = f1 + f2

2. Subtraction (-):
f = f1 - f2








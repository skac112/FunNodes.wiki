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

Flux is a data which "flows" through nodes - it gets to input and is returned modified on output. We don't assume any concrete structure of flux and put as little assumption as possible to define node functionality and composition rules. We define two binary, internal operations on fluxes:

1. Addition (+):
f = f1 + f2

2. Subtraction (-):
f = f1 - f2

The operations are internal in the sense that any flux can be placed as an operand and a result will also be flux. Definition of these operation for concrete fluxes is delegated to implicitly used FluxManager trait implementation which define method for + and -.

## Flux axioms

To be able to properly define node and node composition functionality, we should define some axioms the fluxes have obey to. They are:

1. Addition is associative:
(f1 + f2) + f3 = f1 + (f2 + f3) = f1 + f2 + f3

2. Addition can't "shrink" flux:

f1 + f2 >= f1
f1 + f2 >= f2

3. 







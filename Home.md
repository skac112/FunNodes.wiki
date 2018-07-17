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

Flux is a data which "flows" through nodes - it comes to input and is returned modified on output. We don't assume any concrete structure of flux and put as little assumption as possible to define node functionality and composition rules. We define two binary, internal operations on fluxes:

1. Addition (+):
f = f1 + f2

2. Subtraction (-):
f = f1 - f2

The operations are internal in the sense that any flux can be placed as an operand and a result will also be flux. Definition of these operations is delegated to implicitly used FluxManager trait implementation which define methods for + and -.

## Flux relations

To be able to properly define node and node composition functionality, we should define some axioms the fluxes have obey to, but before we do this we have to define some useful notions of relation between fluxes. So:

1. Conveying - flux f1 is conveyed in flux f2, which is described by:

f1 <= f2

when f2 - f1 + f1 = f2

We can also say that f2 conveys f1.

2. Separation 
Fluxes are separated when:

f1 + f2 - f2 = f1

f2 + f1 - f1 = f2

## Flux axioms

There are following axioms fluxes have to obey:

1. Addition is associative:

(f1 + f2) + f3 = f1 + (f2 + f3) = f1 + f2 + f3

2. Addition can't "shrink" flux:

f1 + f2 >= f1
f1 + f2 >= f2

3. Subtraction can't "grow" flux:

f1 - f2 <= f1

4. There exists a unique empty flux e with properties:

e + f = f

f + e = f

f - e = f

f - f = e

which hold for every flux f.

5. Non-strict conveying uniqueness:

If f1 <= f2 and f2 >= f1 than f1 = f2






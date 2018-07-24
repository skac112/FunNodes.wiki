## _WARNING: Work in progress_

# FunNodes

FunNodes is a library for... managing FunNodes. FunNode (or fn) is a one-argument function. It's input argument is named flux and a result is also a flux. Library enables to model domain-specific functions as nodes and compose nodes in more complex ones, which allows to transfer a task of orchestrating domain-specific functions to a task of composing nodes. That way, many patterns concerning connecting functions and preparing "flux" of data can be used out of the box.
FunNodes is useful in applications where data being processed can be split and merged in some general way described later.

## FunNode

A FunNode (fn) is a "building block" in a library. It is a one-argument function which gets some input "flux" of data as an argument and returns some "flux": F -> F. 
FunNodes can be composed to build more complex FunNodes. Probably the simplest form of composition is sequencing:

fn = fn1(fn2)

Of course, the library would be rather useless if it enabled only such simple composition, possible with ordinary functions. Many more can be created using a concept of selective application described later.

## Flux

Flux is a data which "flows" through nodes - it comes to input and is returned modified on output. We don't assume concrete structure of flux, but whatever it is it must obey some axioms to made it possible to define node functionality and composition rules. 

### Splitting and merging

The defining principle of a flux is its ability to be split and merged. This enables nodes to take "a part" of a flux, process it making some new flux and merge it back to rest of the flux. Or two nodes can split flux between them and process their parts independently and then merge. There are many other possibilities.

### Inclusion

There is an inclusion relation defined for fluxes. It is a transitive, antisimmetric (except for equality) relation which can hold between two fluxes - one flux is included in the other. Flux is always included in itself. 
Based on this we can define some other useful notions and relations:

### Empty flux

There is unique empty flux. It is included in every flux. No other flux is included in it.



We define two binary, internal operations on fluxes:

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

## Selective application

Selective application is an operation of taking a "part" of a data flux and performing a node operation upon it:

fo = n(l(fi))

where fi is an input flux, fo is output flux and l() is a filter node which is used to take a part of input flux to apply it to node. Filter node should behave in "natural" way and only possibly "shrink" flux:

l(f) <= f

## Node composition

Using a selective application, nodes can be composed in various ways.










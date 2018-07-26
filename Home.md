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

There is an inclusion relation defined for fluxes. We say that flux f1 is included in flux f2 or that f2 includes f1. f1 is that a subflux of f2 - its overflux. We write:

f1 <= f2

It is equivalent to:

f2 >= f1

When f1 <= and f1 <> f2 (fluxes are not equal), the inclusion is proper and f1 is a proper subflux of f2 - its proper overlux. We write:

f1 < f2

Inclusion is domain-specific, the only requirement is that it obeys following properties:

1. It is transitive - if f1 <= f2 and f2 <= f3 then f1 <= f3.
2. It is antisimmetric - if f1 <= f2 and f2 <= f1 then f1 = f2.
3. It is reflexive: f = f.

### Empty flux

There is unique empty flux. It is included in every flux. No other flux is included in it.

### Split and merge

Flux can be splitted - making 2 or more subfluxes. Fluxes can be also merged - producing an overflux of each source fluxes. 


## Selective application

Selective application is an operation of taking a "part" of a data flux and performing a node operation upon it:

fo = n(l(fi))

where fi is an input flux, fo is output flux and l() is a filter node which is used to take a part of input flux to apply it to node. Filter node should behave in "natural" way and only possibly "shrink" flux:

l(f) <= f

## Node composition

Using a selective application, nodes can be composed in various ways.










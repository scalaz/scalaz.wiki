
# Introduction

# Laws

## Algebraic
## Operational

# Evaluation

## Data Structures

## Methods

# Variance

# Polymorphic Values

# Naming Conventions

# Partial Functions

# Type Class Encoding

# Extension Methods

# Abstract (a.k.a. Opaque) Data Types

# Syntax Encoding

# Hacks

## Impure Code

 * OK to accept if RT (e.g. lift into IO), not OK to return
 * OK to hide fast impure code beneath pure interface

## Implementation

Implementation details do not matter, no matter how ugly or low-level they might be, provided that:

 1. Implementation details do not leak into the public API. For example, equational and parametric reasoning must still hold for all functional code written against the public API. (We will not consider user code that throws exceptions, uses null values, violates type class coherency, or otherwise engages in non-functional programming.)
 2. The implementor can convince other contributors, through proofs or test cases, that (1) holds.
 3. The implementor can convince other contributors the benefits of the implementation (performance, memory utilization, etc.) outweigh the maintenance costs.
 4. Other contributors are unable or unwilling to provide an alternative design with a superior implementation that also provides the benefits claimed in (3).
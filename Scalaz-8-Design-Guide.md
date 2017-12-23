# Introduction

This is the Scalaz 8 Design Guide.

The document is intended to guide a uniform and consistent structure across Scalaz 8 and its modules.

# Laws

## Algebraic

*TODO*

## Operational

Type classes whose definitions that do not permit algebraic laws may specify _operational_ laws, which may be tested using the Scalaz unit testing framework.

# Evaluation

## Data Structures

*TODO*

## Methods

*TODO*

# Variance

All data structures and type classes should be invariant.

*TODO: Any exceptions?*

# Polymorphic Values

*TODO*

# Naming Conventions

## Suffixes

Each type/data class may be accompanied by one or more traits containing the following suffixes

- `Class` - Simple creation of instances of the type
- `Functions` - Functions operating on and creating instances of the type
- `Instances` - Type class instances for the type
- `Syntax` - Implicit syntax for operating on and creating instances of the type

# Partial Functions

Scala partial functions (`PartialFunction`) may be accepted by Scalaz methods, but may not be returned from them.

# Type Class Encoding

*TODO*

# Extension Methods

All data structures must have methods defined on them sufficient to cover all core functionality, so that data structures may be used directly without any syntax or type classes (@tomasmikula)

# Abstract (a.k.a. Opaque) Data Types

*TODO*

# Syntax Encoding

Additional syntax for existing types is implemented using `Ops` classes.
An implicit class will capture one or more objects and apply functions related to the supported data type.
Whenever possible, the syntax functions should use macros to avoid any runtime costs.

All syntax traits containing `Ops` classes should be included in the `AllSyntax` trait.

# Type class instances

*TODO*

# Documentation

## Scaladoc

*TODO*

## Examples

The `examples` module contains a brief explanation and code samples for each type added to Scalaz 8.
The module will be compiled, and hence type-checked, ensuring working code across all documentation.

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
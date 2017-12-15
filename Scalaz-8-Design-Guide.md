
# Introduction

# Type Class Encoding

# Polymorphic Values

# Hacks

Implementation details do not matter, no matter how ugly or low-level they might be, provided that:

 a. Implementation details do not leak into the public API. For example, equational and parametric reasoning must still hold for all functional code written against the public API. (We will not consider user code that throws exceptions, uses null values, violates type class coherency, or otherwise engages in non-functional programming.)
 b. The implementor can convince other contributors, through proofs or test cases, that (a) holds.
 c. The implementor can convince other contributors the benefits of the implementation (performance, memory utilization, etc.) outweigh the maintenance costs.
 d. Other contributors are unable or unwilling to provide an alternative design with a superior implementation that also provides the benefits claimed in (c).
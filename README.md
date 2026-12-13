# ECMA-55 Minimal BASIC Demo Programs

**Endeavor: Retro-BASIC**  
**Repository: \<[http://source.retro-basic.net/ecma55.demo](http://source.retro-basic.net/ecma55.demo)\>**  
**Version: 1.1.0**  
**Environments: ECMA55 (Minimal BASIC)**  
**Compliance: Retro-Frame 1.1**  
**License: MIT (see `LICENSE`)**  

Copyright (c) 2026 Ingo Boehmer \<ingo@retro-leisure.net\>

with exception of parts from external sources (see chapter 2).

All product names, logos, and brands are property of their respective owners.


## Contents

1. Overview

2. Parts from external sources

3. How to run the programs

4. Usage

5. Security level

6. References


## 1. Overview

This repository provides small **ECMA-55 Minimal BASIC** programs which
are intended to demonstrate the behavior of ECMA-55 conforming interpreters
or compilers.

Development of this software is subject to Retro-BASIC and complies to the
**Retro-Frame Common Documentation**.


## 2. Parts from external sources

Chapter 5 of `doc/demo-doc.txt` and `src/LUNAR.BAS` are taken from **BASIC
Computer Games** and slightly modified to comply with ECMA-55 (in particular,
multiple statements in one line separated by colons were split into seperate
lines and the LET keyword was prepended to each assignment).

The copyright was on David Ahl, respective Creative Computing, who generously
released his work to the public domain in 2022.


## 3. How to run the programs

The Minimal BASIC demo programs are located in the `src/` directory.

In order to run the programs, you need an **ECMA-55 Minimal BASIC** compliant
interpreter or compiler (Retro-C, for example, provides the simple interpreter
**RECMA55**).


## 4. Usage

See `doc/demo-doc.txt` for a description of each demo program.


## 5. Security level

All ECMA-55 Minimal BASIC demo programs have security level *medium*. They
should not do any harm on your computer but do not assume that pseudo-random
number generation by the function `RND` and the statement `RANDOMIZE` is secure
(i.e. not predictable and not revealing any information about your system)
unless the interpreter or compiler assures this property. Otherwise, it may be
necessary to run the ECMA-55 Minimal BASIC demo programs in security level
*low*.


## 6. References

### BASIC Computer Games

BASIC Computer Games (Microcomputer Edition), David H. Ahl (ed.), Creative
Computing, 1978.

### ECMA-55 Minimal BASIC

ECMA-55 Minimal BASIC standard (withdrawn), European Computer Manufacturers
Association, January 1978, see
\<[https://ecma-international.org/publications-and-standards/standards/ecma-55/](https://ecma-international.org/publications-and-standards/standards/ecma-55/)\>.

### RECMA55

Retro ECMA-55-compliant Minimal BASIC Interpreter, see
\<[http://source.retro-c.net/comp.stdc.recma55](http://source.retro-c.net/comp.stdc.recma55)\>.

### Retro-Frame Common Documentation

Retro-Frame Common Documentation, see
\<[http://source.retro-frame.net/common](http://source.retro-frame.net/common)\>.

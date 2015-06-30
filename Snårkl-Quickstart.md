# Background
Snårkl is a high-level language and compiler for verifiable computing. For an introduction to verifiable computing (VC), see the fine [ACM review article](http://cacm.acm.org/magazines/2015/2/182636-verifying-computations-without-reexecuting-them/fulltext) by Walfish and Blumberg. For details on [libsnark](https://github.com/scipr-lab/libsnark), the C++ library targeted by the Snårkl compiler, see, e.g. [SNARKs for C](http://eprint.iacr.org/2013/507) by Ben-Sasson et al.  

# Build
```
git clone https://github.com/gstew5/snarkl.git snarkl
cd snarkl
./prepare-depends.sh
make
```

# Development Environment
Snårkl programs are shallowly embedded in Haskell through the use of 

* Snårkl's `Syntax` and `SyntaxMonad` modules, which define the combinators of the Snårkl language, and 
* the Snårkl `Toplevel`, which exposes the API of the Snårkl compiler.
 
The easiest way to interact with these libraries is in Emacs, using [Haskell's Interactive Mode](https://github.com/haskell/haskell-mode/wiki/Haskell-Interactive-Mode-Setup). Assuming you have a modern `cabal`, set your REPL to `cabal-repl` by adding the following to your `.emacs`:

```
(custom-set-variables
  '(haskell-process-type 'cabal-repl))
```

Navigate to the source directory of the repository and open one of the Snårkl examples:

```
emacs src/examples/Tree.hs
```

Type `C-c C-l` and follow the prompts. In the bottom-left status bar of your Emacs window, you should see a bunch of libraries compiling, followed by `OK.` If you don't see `OK`, something is probably misconfigured.

# Programming 

The Snårkl source language supports a number of expressive features, including: higher-order functions and parametric polymorphism (via the embedding in Haskell) as well as user-defined inductive datatypes. 
In this section, we'll step through `src/examples/Tree.hs`, which gives an example of all of these features in action. 

## Preliminaries

The top of the file turns on two Haskell extensions supported by [GHC](https://www.haskell.org/ghc/), the de facto standard Haskell compiler.

```
{-# LANGUAGE RebindableSyntax #-}
{-# LANGUAGE DataKinds #-}
```

`RebindableSyntax` makes it possible to define our own implementation (given in `src/SyntaxMonad.hs`) of Haskell's monadic `>>=` (bind) syntax, as well as of other basic Haskell syntax. This way, we're able to overload Haskell's monadic `do` syntax (examples below) when writing Snårkl programs.

`DataKinds` facilitates programming Snårkl's typed expression language (`src/TExpr.hs`). It automatically promotes every Haskell datatype to a kind (the type of types), and every value constructor to a type constructor.  

Next begins the `Tree.hs` module proper. 

```
module Tree where

import Prelude hiding
  ( (>>), (>>=), (+), (-), (*), (/), (&&)
  , return, fromRational, negate
  )

import Data.Typeable

import Syntax
import SyntaxMonad
import TExpr                                                            
```

We import `Prelude` hiding the standard implementations of functions re-implemented by Snårkl (in `Syntax` and `SyntaxMonad`). `TExpr` defines the deeply embedded typed expression language manipulated by high-level Snårkl programs. 

## User-Defined Inductive Types

TODO

```
type TF a = 'TFSum ('TFConst 'TUnit) ('TFProd ('TFConst a) ('TFProd 'TFId 'TFId))

type TTree a = 'TMu (TF a)

type Rat    = TExp 'TField Rational
type Tree a = TExp (TTree a) Rational
```

# Compiling

TODO

# Evaluating Rank-1 Constraints

TODO



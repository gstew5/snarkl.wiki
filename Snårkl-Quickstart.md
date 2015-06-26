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

TODO

# Compiling

TODO

# Evaluating Rank-1 Constraints

TODO



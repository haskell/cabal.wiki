This is a list of ideas for projects at BayHac (https://wiki.haskell.org/BayHac2017).  Please add items that you would like to help with, either by answering questions during the hackathon (in person or on #hackage) or by reviewing code.  The project is currently listed as "Cabal dependency solver", but that can be changed if there are enough non-solver projects.

#### Small
- [#4328](https://github.com/haskell/cabal/issues/4328) - Warn when a constraint doesn't match any packages in the index. ([@grayjay](https://github.com/grayjay))

#### Medium
- [#941](https://github.com/haskell/cabal/issues/941) - Improve solver error messages by rerunning the solver with the top-level conflict set. (@grayjay)
- [#4203](https://github.com/haskell/cabal/issues/4203) - Implement allow-newer/allow-older in the solver. (@grayjay)
- [#3502](https://github.com/haskell/cabal/issues/3502) - Print qualified constraints in the freeze file. (@grayjay)
- [#4251](https://github.com/haskell/cabal/issues/4251) - Print a better message when the solver rejects all versions of a package. (@grayjay)
- [#3482](https://github.com/haskell/cabal/issues/3482) - Solver: Prefer flag and stanza goals that have only one choice. (@grayjay)
- [#3488](https://github.com/haskell/cabal/issues/3488) - Solver: Combine goal-ordering heuristics more effectively by assigning scores to goal choices. (@grayjay)

#### Large
- [#4391](https://github.com/haskell/cabal/issues/4391) - Add individual flags to conflict sets in the solver. (@grayjay)
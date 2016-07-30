A package (e.g., `bytestring`) consists of multiple components (e.g., a library and its test suite). There are several motivations behind having multiple components in a package:

* It is convenient to not have to write a second package just to hold the test suite for a library. Part of this is historically motivated, as in the old days it was far more difficult to do development on a collection of packages than it was on a single package. But there is large amount of metadata, e.g., authorship, versioning, the package description, which would be needlessly duplicated if you needed to publish a separate package.

* The package serves as an abstraction barrier: components internal to a package have access to APIs that package authors don't want to expose to the wider world. One common "trick" which is used to achieve this (e.g. as seen in cabal-install), is that a test library will literally recompile the library modules it depends on to get access to private APIs that are not otherwise available. Similarly, test suites and benchmarks are not externally useful, except as support code for a library; it makes little sense to put them into separate packages.

* A test suite will usually have a different set of dependencies than the library proper. Assuming that you want both the library and the test suite in the same package, you need a way to specify distinct sets of dependencies for each of them, and the component is the logical distinction between the two.

Unfortunately, components were not designed into Cabal at the beginning, and thus Cabal's support for components was not so much designed as evolved. But there is a basic guiding principle that components are an **internal implementation detail** of a package: the `Setup` interface configures and builds a package as a whole, and internally this may mean that several components get built. Over the years we have accumulated options which violate this principle (`--enable-tests`, explicit arguments to `build`, `ComponentDeps` in cabal-install) but the core architectural principle still holds.

In this document, I propose a **component** oriented design for Cabal, where every essential operation is done on a per-component basis.  This design has multiple benefits:

1. It makes it possible for package managers like cabal-install and Stack to organize builds on a per-component basis, improving parallelism (e.g., when a package contains many independent executables) and making it easier to avoid unnecessary rebuilds when a new component is built. In fact, this feature has been long requested by the community, see: https://github.com/haskell/cabal/issues/2802

2. It solves the cyclic dependency problem where a test suite depends on a testing library that depends on the the library being tested. Now the test suite can be built independently from the library, after the testing library has been built.

3. It allows for an architecturally sound implementation of Backpack, as the process of instantiating requirements of a Backpack only makes sense for libraries, rather than an entire package (an executable and test suite cannot be instantiated in any meaningful sense).

I have divided this proposal into two parts: first the changes necessary for the Cabal library (which is shared between cabal-install and Stack), and then a description of how cabal-install can take advantage of this new feature. I haven't written how Stack can use this feature, mostly because I am not too familiar with the internal architecture of Stack.

Cabal
-----

Currently, the Cabal library defines an command line API via the `./Setup configure` command. A conventional invocation of this command from, e.g., `cabal-install`, might look like this:

```
./Setup configure --ghc --prefix=$HOME/.cabal --user --ipid=package-name-1.0-abcdefg --dependency=array=array-0.5.1.0-abcdef1234567 --dependency=base=base-4.8.2.0-abcdef123456 --dependency=tasty=tasty-1.0-abcdef123456 --enable-tests --exact-configuration --disable-benchmarks
```

There are a few important flags: `--ipid` specifies the *installed package identity* that the package will be built under: this is identifier is a unique identifier chosen by the package manager (for example, `cabal new-build` computes this identifier by hashing all of the possible inputs into the build, with the hope that the hash uniquely determines all of the build products of the package), and `--dependency=pkgname=ipid-1.0-abcdef` specifies a specific dependency to be used during the build of all the components.  Notice that this particular command has `--enable-tests` passed (thus enabling the building of the test suite) and specifies which version of `tasty` (a test library) should be used. This command configures both the library and the test suite of this package *simultaneously*.

cabal-install
-------------
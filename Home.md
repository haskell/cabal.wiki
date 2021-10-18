### cabal-install tool (version 3.6.0.0)
`cabal-install` is the command line interface to Cabal and hackage. This is the package that provides the `cabal` command line program. See the [change log](http://hackage.haskell.org/package/cabal-install/changelog) for information about what's new in this version.

**Released**: September 2021

**Source download**: cabal-install-3.6.0.0.tar.gz

**Binary download for Windows (x86-64)**: [cabal-install-3.6.0.0-x86_64-windows.zip](https://linkify.me/13lTyTQ)

**Binary download for macOS (x86-64)**: [cabal-install-3.6.0.0-x86_64-darwin.tar.xz](https://downloads.haskell.org/~cabal/cabal-install-3.6.0.0/cabal-install-3.6.0.0-x86_64-darwin.tar.xz)

**Binary download for Linux (x86-64, requires glibc 2.12 or later)**: [cabal-install-3.6.0.0-x86_64-linux.tar.xz](https://downloads.haskell.org/~cabal/cabal-install-3.6.0.0/cabal-install-3.6.0.0-x86_64-linux.tar.xz)

**Binary download for Debian 10 (aarch64, requires glibc 2.12 or later)**: [cabal-install-3.6.0.0-aarch64-linux-deb10.tar.xz](https://downloads.haskell.org/~cabal/cabal-install-3.6.0.0/cabal-install-3.6.0.0-aarch64-linux-deb10.tar.xz)

**Binary download for Debian 10 (armv7, requires glibc 2.12 or later)**: [cabal-install-3.6.0.0-armv7-linux-deb10.tar.xz](https://downloads.haskell.org/~cabal/cabal-install-3.6.0.0/cabal-install-3.6.0.0-armv7-linux-deb10.tar.xz)

**Binary download for Alpine Linux (x86-64)**: [cabal-install-3.6.0.0-x86_64-linux-alpine.tar.xz](https://downloads.haskell.org/~cabal/cabal-install-3.6.0.0/cabal-install-3.6.0.0-x86_64-linux-alpine.tar.xz)

**Binary download for FreeBSD (x86-64)**: [cabal-install-3.6.0.0-x86_64-freebsd.tar.xz](https://downloads.haskell.org/~cabal/cabal-install-3.6.0.0/cabal-install-3.6.0.0-x86_64-freebsd.tar.xz)

Packages for Ubuntu Linux (multiple versions) are available on [hvr's PPA.](https://launchpad.net/~hvr/+archive/ubuntu/ghc)

Packages for Debian (multiple versions) are available on the [Haskell.org APT repository.](http://downloads.haskell.org/debian/)

Packages for Windows are available via [Chocolatey.](https://chocolatey.org/packages/cabal)

HEAD binaries for macOS are available on [haskell.futurice.com](https://haskell.futurice.com/)

You also can use [ghcup](https://www.haskell.org/ghcup) to install cabal-install on linux and macOS

The source package requires the Cabal package above and also further packages, which can be found on Hackage.




Cabal is a Common Architecture for Building Applications and Libraries in the [Haskell](http://www.haskell.org) programming language. It was originally the subject of a [proposal](http://www.haskell.org/cabal/proposal/) by a team of influential Haskell implementors to unify the then-disparate methods for turning a collection of `.hs` files into a program that could be run. It consists of several components:

* The Cabal package specification format, for writing files that contain metadata about a Haskell library or program, such as its name, version, author, build dependencies, etc.
* The Cabal library, which parses files in the format of the same name and translates them into compilerspeak.
* The [[cabal-install]] tool, which provides a nice interface for fetching packages from the package repository Hackage, and using Cabal to configure, compile, and install them.

## Resources for users

The [Cabal website](http://www.haskell.org/cabal/) has a bunch of documentation and related resources, including the [user guide](http://www.haskell.org/cabal/users-guide/), and is probably where anyone interested in *using* Cabal should go for help.

Some things have been written sufficiently recently that they haven't made it into the guide yet:

* [[Upgrading tests]]

### Reporting bugs

We use the GitHub [issue tracker](https://github.com/haskell/cabal/issues?state=open) for both Cabal and cabal-install.

## Resources for developers

General information:

* [[Style guide]] – there isn't one yet, but there's a discussion about what there should be.
* Have a look at the content [[migrated from the Hackage Trac wiki|Migration from trac]].
* [[Making a release]] - step-by-step guide to making a release of Cabal and cabal-install.
* [[Potential Refactors]] - if you have some time to spare

For asking questions:

* The development [mailing list](http://www.haskell.org/mailman/listinfo/cabal-devel).
* The `#hackage` IRC channel on libera.chat. Many Cabal developers also hang out in `#ghc`.
* We have a [Slack team](https://haskell-cabal.slack.com/), which is primarily used to get build notifications for pull requests. To get issued an invite, fill in your email at [this sign up page](https://haskell-cabal.herokuapp.com). Contact @ezyang if you have any problems with these.

## This wiki

Information that should be attached to development of the Cabal library and cabal-install tool goes on this wiki. Information about how to use Cabal or cabal-install should end up in the user's guide, but drafting something to go in there counts as development information, so goes on the wiki :)

If you want a quick chat, go to IRC. If you want a thoughtful discussion, go to the mailing list. If that discussion proves fruitful, write a wiki article about it! Much wisdom is stored in ML archives but inscrutable to the casual observer; wiki articles are much easier to find and update.

GitHub wikis are built on [Gollum](https://github.com/gollum/gollum), and information on how to use them is detailed [in its README](https://github.com/gollum/gollum/blob/master/README.md). They support a variety of markup languages, but for consistency's sake, we should probably stick to using Markdown everywhere.
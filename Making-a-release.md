## Release checklist

### Making a minor or patch release

These releases should be mainly composed of bugfix backports from `master`. The API exposed by the libraries must not change in a breaking way for current consumers. The `cabal` file format (syntax & grammar) must not change at all.

0. Make sure that dependency constraints are up-to-date.
1. Changelog generation: See [CHANGELOGS](#changelogs)
2. Bump version numbers: See [Bumping version]()

### Common steps

#### CHANGELOGS:
  1. Prerequisite: Install https://codeberg.org/fgaz/changelog-d
  2. Create a PR log for the release you are targeting `git log --pretty=oneline --no-color <package>-v<source>..<destination> > <destination>.prlog`. For instance: `git log --pretty=oneline --no-color cabal-install-v3.10.2.1..HEAD > 3.10.3.0.prlog`
  3. Run: 
```bash
# For now, put Cabal-syntax and cabal-install-solver PR changelogs items into Cabal and cabal-install changelogs:
$ changelog-d --long --package Cabal --prlog 3.10.3.0.prlog >> Cabal.changes
$ changelog-d --long --package Cabal-syntax --prlog 3.10.3.0.prlog >> Cabal.changes
$ changelog-d --long --package cabal-install --prlog 3.10.3.0.prlog >> cabal-install.changes
$ changelog-d --long --package cabal-install-solver --prlog 3.10.3.0.prlog >> cabal-install.changes
```
 (it seems the git log does not affect which PRs are included and is only used to generate warnings, which is why changelogs need to be generated on the release branch, where the tiny files in `changelog.d/` exactly match what's being released)

  5. Manually integrate the content of these `.changes` files into the changelog files of the Cabal and cabal-install packages.
  6. Manually deduplicate entries in the files if needed
  7. Forward-port the changelogs PR to the `master` branch because it is the authoritative branch for changelogs. All links in changelogs point to it.

#### Bumping version numbers

1. Create a PR that targets the branch you're releasing (not `master`)
2. Change the `version` fields in:
    * `Cabal-syntax/Cabal-syntax.cabal`
    * `Cabal/Cabal.cabal` 
    * `cabal-install-solver/cabal-install-solver.cabal`
    * `cabal-install/cabal-install.cabal`
    * `doc/conf.py`
    * `Makefile`
3. Change the dependency constraints on `Cabal-syntax` and `Cabal` to the new version where they are needed in the repo (like `cabal-testsuite/cabal-testsuite.cabal` and `bootstrap/cabal-bootstrap-gen.cabal`).
4. Update the list of GHC versions in `.github/workflows/bootstrap.yml` and `.github/workflows/validate.yml` to account for the latest minor versions
5. Re-generate the bootstrap build plans (json files) by running `make bootstrap-jsons`.

### Cabal 

* note: most of the changes should be done on branch master and backported to the release branch.

* Make sure `cabal-version` of Cabal and Cabal-syntax is *not* the latest cabal file format version and that it is within the backwards compat range: We assure a period of 5 years. Look at the [file format changelog](https://cabal.readthedocs.io/en/stable/file-format-changelog.html) to see which `cabal-version` was released five years ago.

---

* bump copyright years everywhere on branch master so that it doesn't have to be repeated on each branch
* optionally remove whatever cruft doesn't build from Hackage, without the whole repo being available, but is present in .cabal (https://github.com/haskell/cabal/issues/8439)
* review tickets labelled with the release number or with that milestone or in a relevant release project; review&merge anything there, bump the others to the future release
* [Add the new SPDX License List data](https://github.com/haskell/cabal/wiki/Updating-the-license-list) (warning: this is a breaking PVP change, so should be done on major versions only!)

---

* on release branch bump Cabal version to the desired release (or pre-release) version in all relevant *.cabal files (and deps versions on cabal packages; also verify hackage-security and other tools (in its repo; anything else?) have proper cabal bounds)
* if this is the first major version release, bump master branch to the next odd version (alternatively, wait until the new cabal is on Hackage, to avoid CI breakage due to Custom Setup; the same applies to some next steps on master)
* in `setup-depends` of `cabal-testsuite/cabal-testsuite.cabal`, apparently the version needs to be the most recent stable release on Hackage or else exceptions are thrown (Custom setup fun)
* ask a professional to prod `.gitlab-ci.yml` into cooperation

---

* bump version in `Cabal/Makefile` and `doc/conf.py` (on release branch and on master)
* `make bootstrap-jsons` for CI to pass and then again after Hackage release to actually use the new cabal --- do this on the release branch only as much as needed for CI to pass (or even not at all) and only on master branch actually add new GHCs and refresh to use the new version of cabal (the odd numbered version from master branch)

---

* update Cabal/ChangeLog.md pointing to the new release-notes; if it's a pre-release, use a tag or commit to have a permanent link
* regardless if that's a pre-release or release, check out to the release branch and remove all the tiny changelog files from `changelog.d/` ( if it's a pre-release, its changelog is going to be included in the next major version's changelog, so the tiny changelogs are not needed); forward-port this PR to master branch so that the same files are removed on master branch
* remove release notes from pre-release a couple of numbers back (not to invalidate too early people's links done not via a tag or a commit)
* cabal check in all relevant directories

---

* cabal sdist
* upload candidate for Cabal-syntax and Cabal
* verify that haddocks build for all the packages and that they look good; perhaps upload them to candidates for others to have a look
* check the resulting Hackage page
* post the candidate to #hackage and get feedback
* verify that the link to release notes inside changelog on Hackage works
* release the candidate
* Make tags:

```bash
git tag -s -u <your PGP key ID> Cabal-vxxxx
git tag -s -u <your PGP key ID> Cabal-syntax-vxxxx
git tag -s -u <your PGP key ID> cabal-install-vxxxx
git tag -s -u <your PGP key ID> cabal-install-solver-vxxxx
```

* git push upstream --tags
* wait 30min until gitlab CI kicks in for the tag and see the artifacts at https://gitlab.haskell.org/haskell/cabal/-/pipelines/, for each artifact click Browse, then out/
* manually copy the artifacts to a newly created local directory `release/`
* then copy the `cabal sdist` tarballs as the source tarballs (not the whole source trees, e.g., no bootstrap files)
* create and sign checksums using something like `sha256sum * > SHA256SUMS; gpg --detach-sign SHA256SUMS`
* check with `gpg --verify SHA256SUMS.sig`
* be sure that your public key has been uploaded to a few well-known public keyservers
* copy all files from `release/` to the downloads site using `sftp cabal@downloads-origin.haskell.org`, creating the remote release directory first
* prod the CDN via `curl -X PURGE http://downloads.haskell.org/~cabal/` (and/or check at https://downloads.haskell.org/~cabal/?foo) (TODO: both seem to have stopped working in some cases)
  * If the tarballs have been mistakenly uploaded and you need to replace them, be sure to run PURGE on the exact paths.
* update the -latest symbolic links on the downloads site
* create a ghcup PR to include the new cabal release, such as https://github.com/haskell/ghcup-metadata/pull/28
* add a new version to https://readthedocs.org/dashboard/cabal/edit/, and add a hacky tag, such as 3.8.1+0, to update the `stable` version of docs (our normal tags are not legal for them)
* make a minimalist github release (not for pre-releases)
* create, review and merge an update PR at https://github.com/haskell/cabal-website, possibly touching only download.html
* cd cabal-website; `sftp cabal-site@webhost.haskell.org`
* cd cabal
* put download.html
* exit
* wait (sometimes hours) until CDN kicks in and verify at https://www.haskell.org/cabal/download.html that it looks fine and new links work
* prepare a list of contributors for the release, e.g., `git log --use-mailmap --pretty=format:%an Cabal-v3.6.1.0...Cabal-v3.8.1.0 | sort -u` and don't forget to mention "reviewers, devops and others"
* advertise on discourse, haskell-cafe and cabal-devel (how to install using ghcup (ghcup install cabal --url https://downloads.haskell.org/~cabal/cabal-install-3.8.1.0-rc1/cabal-install-3.8.1.0-x86_64-linux-deb10.tar.xz 3.8.1.0), changelogs, how great our community is and how we love and cherish collaborators, known important bugs and that if anybody is keen to see a particular bug go before 3.8.1.0, the window is now very narrow but we will try to help the interested person squash the bug)
* ask kind souls to cross-post to Discord, cabal-devel mailing list, Twitter, Reddit, LinkedIn, copy the links to #hackage so that others can upvote
* party

#### For release for new GHC version:

- Update GHC flags in `normaliseGhcArgs` in `Distribution.Simple.Program.GHC`
- and add the GHC version to `supportedGHCVersions` in `Distribution.Simple.Program.GHC`
- Update `Language.Haskell.Extension` list, if there are new GHC extensions (compare with `ghc --supported-languages` to determine if there are any)
- Update `setupMinCabalVersionConstraint` (in `Distribution.Client.ProjectPlanning`)


#### For pre-releases 

* Don't publish Hackage candidates nor make github releases, don't mention the release at the Cabal website, but advertise somewhere, with links to downloads
* If it's a pre-release of 3.8, make the version 3.8.0.date
* On cabal downloads site, create directories with suffixes 3.8.1.0-rc1
* The full release is going to be 3.8.1.0
* The pre-release changelog is going to be included in the full release changelog
* Wait 1 month for the full release or another rc as needed

### cabal-install

* bump cabal package deps and versions, probably as part of the sweep above
* (probably) bump cabal version in doc/conf.py, Cabal/Makefile and .gitlab-ci.yml
* update the list of bootstrapped GHCs up to the previous stable GHC version, refresh all bootstrap files, make sure CI checks all of them --- this is only needed for master branch
* copy changelog and release notes to master branch
* cabal check in all relevant directories
* cabal sdist
* upload candidate for cabal-install-solver and cabal-install
* check the resulting Hackage page
* post the candidate to #hackage and get feedback
* verify that the link to release notes inside changelog on Hackage works
* release the candidate
* git tag -s cabal-install-vx.x.x.x
* git push upstream --tags
* go to point "wait 30min" for Cabal above

### Misc

Related tickets (some possibly outdated; please copy the relevant content and close as appropriate and remove from this list; also, add others): https://github.com/haskell/cabal/issues/3181  https://github.com/haskell/cabal/issues/7289


---

All below this line is outdated, but should be scavenged for creating a new release checklist above this line.

---


# The last content of https://github.com/haskell/cabal/blob/master/release-checklist.md

## For major release

- Add new SPDX License list data (warning: this is a breaking PVP change, so should be done on major versions only!)

## For release for new GHC version:

- Update GHC flags in `normaliseGhcArgs`, and add the GHC version to
  `supportedGHCVersions` (`Distribution.Simple.Program.GHC`)
- Update `Language.Haskell.Extension` list, if there are new GHC extensions (compare with `ghc --supported-languages` to determine if there are any)
- Update `setupMinCabalVersionConstraint` (in `Distribution.Client.ProjectPlanning`)
- Update `Cabal.Distribution.Simple.GHC` to include new GHC version


# The last content of https://github.com/haskell/cabal/wiki/Making-a-release

## Pre-work
You will need to to

 * have SFTP access to www-origin.haskell.org (ask admin@haskell.org),
 * be in the cabal group on that server (ask admin@haskell.org), and
 * be listed as a maintainer of the Cabal and cabal-install packages on Hackage (ask one of the existing maintainers).

Also ensure that you have the following setup:
  * A GPG key - for signing the release tags. Check with `gpg --list-keys`
  * GHC and the profiling libraries installed
    * Under Ubuntu you can install these from this PPA https://launchpad.net/~hvr/+archive/ubuntu/ghc `apt-get install ghc-7.8.4 ghc-7.8.4-prof`

```sh
# Check out the major branch you're making a release based on (you might need -b if it doesn't exist).
git checkout X.YY

# Make sure you have all the changes.
git pull

# Repeat for every commit in master that should be part of this release.
git cherry-pick -x <commit on master>
```

## Make a release of Cabal, the library

```sh
# The version you're releasing.
export VERSION=X.YY.M.P

# Check what's new since the previous release of Cabal.
git log Cabal-v<previous release>.. -- Cabal/

# Update the changelog by summarizing the above commit log (feel free to
# editorialize).
cd Cabal
$EDITOR changelog

# Bump the version number (depending on if this is a major, minor, or patch release).
$EDITOR Cabal.cabal
$EDITOR Makefile

# Commit the changes.
git commit -am "Bump Cabal version number to v${VERSION}"

# Make sure that the library builds and that the tests pass.
cabal sandbox init
cabal clean
cabal install --enable-tests --only-dependencies
cabal configure --enable-tests
cabal build
cabal test

# Push to the build bot (https://travis-ci.org/haskell/cabal) and wait for
# the results. This exercises additional GHC versions and can take a couple of hours.
git push

# Update the Makefile for the release (KIND=cabal-latest, SSH_USER=<you>).
# These changes shouldn't be committed and can be reverted once the release is done.
$EDITOR Makefile

# Make the release (includes uploading the tarball to haskell.org/cabal).
make release
# TODO(rthomas) The `-latest` symlinks still need to be updated, this is a bit of a pain with sftp.

# Upload the tarball to Hackage as well.
cabal upload dist/Cabal-${VERSION}.tar.gz

# Tag the release - you will need to unlock your GPG key to sign this (you should be prompted)
git tag -a -s -m "Cabal ${VERSION}" Cabal-v${VERSION}
git push && git push --tags

# Update the website. Change the links in download.html to point to the latest release.
# ssh haskell.org
# $EDITOR /home/web/haskell.org/cabal/download.html
# TODO(rthomas) - This needs to be downloaded with sftp, edited and then uploaded again...

```

## Make a release of cabal-install, the executable

Make sure the corresponding Cabal library version (e.g. the one you built above) is installed before you start.

```sh
# The version you're releasing.
export VERSION=X.YY.M.P

# Check what's new since the previous release of Cabal.
git log cabal-install-v<previous release>.. -- cabal-install/

# Update the changelog by summarizing the above commit log (feel free to
# editorialize).
cd cabal-install
$EDITOR changelog

# Bump the version number (depending on if this is a major, minor, or patch
# release). You might need to bump the dependency on Cabal as well, if this
# cabal-install release should accompany a new major Cabal release.
$EDITOR cabal-install.cabal
$EDITOR bootstrap.sh

# Commit the changes.
git commit -am "Bump cabal-install version number to v${VERSION}"

# Make sure that the executable builds.
cabal update
cabal sandbox init
#cabal sandbox add-source ../Cabal  # If you're building against in-tree Cabal
cabal clean
cabal install --only-dependencies
cabal configure
cabal build

# Make sure bootstrapping works.
cabal sdist
cp dist/cabal-install-${VERSION}.tar.gz /tmp
pushd /tmp
tar zxf cabal-install-${VERSION}.tar.gz 
cd cabal-install-${VERSION}
sh bootstrap.sh 
popd

# Push to the build bot (https://travis-ci.org/haskell/cabal) and wait for
# the results. This exercises additional GHC versions.
git push

# Upload to Hackage.
cabal upload dist/cabal-install-${VERSION}.tar.gz

# Tag the release.
git tag -a -s -m "cabal-install ${VERSION}" cabal-install-v${VERSION}
git push && git push --tags

# Update the website. Change the links in download.html to point to the latest release.
sftp cabal-site@www-origin.haskell.org
cd cabal/release
mkdir cabal-install-$(VERSION)
cd cabal-install-$(VERSION)
lcd dist
put cabal-install-$(VERSION).tar.gz
# TODO(rthomas) the cabal-install-latest symlink still needs to be updated

# Update the download.html page
# Update the GitHub releases page

```
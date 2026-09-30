## Release checklist

Pick one of section A or B below depending on what kind of release you're making. Either section will call out to section C for common steps. You don't need to go over section C separately.

### A Making a minor or patch release (AKA major-not-forcing release)

These releases should be mainly composed of bugfix backports from `master`. The API exposed by the libraries must not change in a breaking way for current consumers. The `cabal` file format (syntax & grammar) must not change at all. Normally the release name is EPOCH.MAJOR.\<the next available integer\>.0.

#### A.1 Before the release

1. Pre-flight Checks: See [Preflight checks](#c1-preflight-checks)
2. Changelog generation: See [CHANGELOGS](#c2-changelogs)
3. Bump version numbers: See [Bumping version numbers](#c3-bumping-version-numbers)
4. Tag the release: See [Tagging the release](#c4-tagging-the-release)
5. Upload release candidates: See [Uploading package release candidates to Hackage](#c5-uploading-package-release-candidates-to-hackage)
6. Publish artifacts: See [Publishing the artifacts](#c6-publishing-the-artifacts)
7. Publish everything else: See [Publishing everything else](#c7-publishing-everything-else)
8. Tweak things as needed, merge patches to fix regressions
9. Re-upload the candidates on Hackage based on the latest tag, and publish them

#### A.2 After the release

1. prepare a list of contributors for the release, e.g., (one-line, comma-separated list)

    ```
    git shortlog -s Cabal-v3.16.1.0..Cabal-v3.18.1.0 |
      awk -F'\t' '{printf "%s%s", sep, $2; sep=", "} END {print ""}'
    ```

    Don't forget to mention "reviewers, QA testers, devops and others"
2. advertise on discourse, haskell-cafe and cabal-devel and in particular, mention: 
    * How to install using ghcup
    * Changelogs
    * Fixed regression compared to the previous version
    * Regressions still unfixed 
    * How great our community is and how we love and cherish collaborators
3. ask kind souls to cross-post to Mastodon, Matrix (#haskell-tooling and #haskell-language-server), Discord, Twitter, Reddit. Copy the links to #hackage so that others can upvote
4. Move the tickets that haven't made it to the release to the next one.
5. party :partying_face: 

### B Making a major release (AKA major-forcing release)

Normally the release name is EPOCH.MAJOR.1.0.

##### B.1 Before the release

NOTE:  In case of difficulties, some `master` tasks can be postponed, especially regenerating boostrap plans, because it's not critical for development on `master` branch, unlike proper version numbers.

1. Consider upgrading `fourmolu` and reformating the codebase with the new version of it. We want to do it at least every two major releases of GHC/Cabal. Important to do it before the cut (the next step) so that backports don't bump into formatting conflicts.
0. Cut a new branch for the new major release named `EPOCH.MAJOR` (like `3.10` or `3.12`).
    - As a side effect, a readthedocs version will be created according to [this rule](https://github.com/haskell/cabal/issues/10712#issuecomment-2571577316)
0. If this release corresponds to a new GHC release, make a release checklist issue (for example https://github.com/haskell/cabal/issues/9729). This issue will be used not only for tracking on our end, but for synchronization with the GHC Team one of whom will be a liaison via the issue.
1. Pre-flight Checks: See [Preflight checks](#c1-preflight-checks)
2. [Add the new SPDX License List data](https://github.com/haskell/cabal/wiki/Updating-the-license-list) (warning: this is a breaking PVP change, so should be done on major versions only!) This is **not** optional! (It is constantly changing as new licenses are added, and if we don't keep up we will get bug reports for unsupported licenses.) 
3. Changelog generation: See [CHANGELOGS](#c2-changelogs)
4. Bump version numbers on the release branch to the release: See [Bumping version numbers](#c3-bumping-version-numbers)
1. Bump the versions again, this time on `master`, to the next __odd__ version (e.g. `3.11` -> `3.13`) in all the same places as in the previous step.
1. Bump copyright years everywhere on branch master so that it doesn't have to be repeated on each branch and backport the PR to your release branch
1. Check the corresponding `Release checklist for GHC X.X` ticket (e.g., https://github.com/haskell/cabal/issues/9729), if there is one, perform the actions, tick the boxes and make sure nothing is missing that should be done before the packages are published on Hackage.
1. Upload release candidates: See [Uploading package release candidates to Hackage](#c4-uploading-package-release-candidates-to-hackage)
1. Publish artifacts: See [Publishing the artifacts](#c5-publishing-the-artifacts)
1. Publish everything else: See [Publishing everything else](#c6-publishing-everything-else)
1. Tweak things as needed, look for new issues labelled "regression in ...", merge patches that fix regressions
1. Re-upload the candidates on Hackage based on the latest tag, and publish them

**WARNING:** avoid naming your working branches for PRs with names _starting with_ the branch name, as they will be matched by [our](https://github.com/haskell/cabal/settings/branches) [branch protection rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) and you will run into restrictions as a result.

##### B.2 After the release

0. Re-run `make bootstrap-jsons` and submit a PR to `master`, if the plans are not up to date (e.g., because package bounds have not been bumped soon enough or there were technical difficulties).
1. Move the tickets that haven't made it to the release to the next one.
3. prepare a list of contributors for the release, e.g., `git log --use-mailmap --pretty=format:%an Cabal-v3.6.1.0...Cabal-v3.8.1.0 | sort -u` and don't forget to mention "reviewers, QA testers, devops and others"
4. advertise on blog.haskell.org (how to install using ghcup (ghcup install cabal --url https://downloads.haskell.org/~cabal/cabal-install-3.8.1.0-rc1/cabal-install-3.8.1.0-x86_64-linux-deb10.tar.xz 3.8.1.0), changelogs, how great our community is and how we love and cherish collaborators, known important bugs and that if anybody is keen to see a particular bug go before 3.8.1.0, the window is now very narrow but we will try to help the interested person squash the bug)
5. ask kind souls to cross-post to haskell-cafe cabal-devel, Discourse, Discord, cabal-devel mailing list, Twitter, Reddit. Copy the links to #hackage so that others can upvote
6. party :partying_face: 

### C Common steps

#### C.0 Special minor release checks

Sometimes we make a major release of `cabal-install` along with the `Cabal` release done before a GHC major release (`Cabal` is a boot library, so must be released _before_ a GHC major release). If we do this, we usually need to do a minor release after the GHC release to bring it into alignment with the released GHC.

* Make sure the newly released GHC is listed as a supported version in `Cabal`, making a PR updating the supported versions if needed.
* Any other adjustments needed for the new GHC that were missed as part of the major release, possibly due to late GHC merge requests.

#### C.1 Preflight checks

The goal is to create or backport all needed PRs in this step so that the list of PRs is finalized before changelog generation and so no PRs are missed in the changelog. CI PRs are exempt since they emerge from much later steps to do with binary builds, but it's fine because they are not recorded in the changelog.

1. Keep `cabal-version` of all our .cabal files *below* the latest cabal file format version and, unless you really need any new features, even between 3 and 6 years old so that any cabal-install from within the 3 year backward compat window can build everything. See #11972 for why occasionally bump at all. Bump only during major releases. Look at the [file format changelog](https://cabal.readthedocs.io/en/stable/file-format-changelog.html) to see which `cabal-version` was released 3 years ago (the SPDX License List version gives away the date).

2. Check for new `ghc` options: `comm -13 <(ghc-oldver --show-options | sort) <(ghc-newver --show-options | sort) | grep '^-f'`. Note that these can pop up in `ghc` minor versions! Options that do not change generated artifacts (most of them do, so cabal assumes the worst) need to be recorded in `Cabal/src/Distribution/Simple/Program/GHC.hs`. Add such options in `simpleFilters` if they take no parameters or integer parameters, otherwise in `argumentFilters`.

4. Run `cabal outdated` in `./Cabal`, `./cabal-install`, `./Cabal-syntax`, `/Cabal-hooks`, `./hooks-exe` and `./cabal-install-solver` and update as needed.

5. Commit the changes to `master`, then backport them to the release branch. You may also want to backport to still-supported branches. (e.g. if we are releasing `3.12`, we will commit to `master`, backport to `3.12` *and* backport to `3.10`.)

#### C.2 CHANGELOGs  

One challenge with changelogs is to manage the duplication of entries between the `Cabal` and `cabal-install` packages. Changes that substantially affect both the library API and the behavior of `cabal-install` shall be reported in both packages, e.g., because some users read only one of the changelogs. On the other hand, if the Cabal change is minor and doesn't alter the API or if the cabal-install behavior is barely changed, then no duplication is necessary. Use your best judgment.

You should wait before all backports are merged (including SPDX licenses) before starting with changelogs. This way you ensure you can sweep all changelogs file in one go.

1. Prerequisite: Install  https://codeberg.org/fgaz/changelog-d
1. Switch to the release branch.
1. Create a PR log for the release you are targeting `git log --pretty=oneline --no-color --decorate-refs='*' <package>-v<source>..<destination> > <destination>.prlog`. For instance: `git log --pretty=oneline --no-color --decorate-refs='*' cabal-install-v3.10.2.1..HEAD > 3.10.3.0.prlog`
1. Run:

    ```
    # For now, put Cabal-syntax and cabal-install-solver PR changelogs items into Cabal and cabal-install changelogs:
    $ changelog-d --long --package Cabal --prlog 3.14.0.0.prlog >> Cabal.changes
    $ changelog-d --long --package Cabal-syntax --prlog 3.14.0.0.prlog >> Cabal.changes
    $ changelog-d --long --package cabal-install --prlog 3.14.0.0.prlog >> cabal-install.changes
    $ changelog-d --long --package cabal-install-solver --prlog 3.14.0.0.prlog >> cabal-install.changes
    $ changelog-d --long --package Cabal-hooks --prlog 3.14.0.0.prlog >> Cabal-hooks.changes
    ```

    **Note: sanity checking.** The git log does not affect which PRs are included in the release notes and is only used to generate warnings, which is why changelogs need to be generated on the release branch, where the tiny files in `changelog.d/` exactly match what's being released. The warnings about "missing PRs" are not very useful at present (Sep 2024) because `changelog-d` doesn't understand backports.

1. Manually integrate the content of these `.changes` files into the changelog files/release notes of the Cabal and cabal-install packages.
2. Manually deduplicate entries inside individual files if needed. (Different files are permitted to contain duplicate entries if a change touches both the library and the tool.)
3. Add sections for the release to `Cabal/ChangeLog.md`, `Cabal-syntax/ChangeLog.md`, `cabal-install/ChangeLog.md`, `cabal-install-solver/ChangeLog.md`, `Cabal-hooks/CHANGELOG.md` and `hooks-exe/changelog.md`. These should point to the respective changelog files on `master`.
4. Add an “Unresolved” section. In this section, put issues that are marked as “regression” in the issue tracker and we did not manage to fix in time for the release, so that users are warned.
    - Between minor releases: all regressions that bubbled up between (minor) releases should be mentioned.
    - Between major releases: use your judgement and mention only regressions which are important. You don’t need to paste the whole list of regressions by default. 
5. Make a PR that adds the new changelogs and cleans up the `changelog-d` directory (except `changelog-d/config`), preferably with two separate commits (adding the notes and removing the files, respectively).
6. Forward-port the changelogs PR to the `master` branch because it is the authoritative branch for changelogs. All links in changelogs point to it. Note that this should be merged before the actual release so it's already in place.

**Note on contents of `changelog-d/` directory.** Regardless if that's a pre-release or release, all the tiny changelog files from `changelog.d/` should be removed. If it's a pre-release, its changelog will be included in the next major version's changelog, so the tiny changelogs are not needed any more. (Beware: there is a file `config` which must not be removed.) 

#### C.3 Bumping version numbers

In the points below, start by creating PRs that target the branch you're releasing (not `master`). A single PR can implement many points. Afterward, if major version release, most of the same tasks need to be performed for the `master` branch (see B.1, for instance), but usually the PRs can't be forward-ported from the release branch to `master`, because the versions on `master` differ.

1. If necessary, make sure dependencies on `base` have been updated. (This may happen during apparent minor releases if a major release was done in support of a new GHC release!)
1. Update the `version` fields in the following places:
    * `Cabal-syntax/Cabal-syntax.cabal`
    * `Cabal/Cabal.cabal` 
    * `cabal-install-solver/cabal-install-solver.cabal`
    * `cabal-install/cabal-install.cabal`
    * `Cabal-hooks/Cabal-hooks.cabal` (on both branches but only at major release or API change)
    * `hooks-exe/hooks-exe.cabal`
    * `doc/conf.py`
    * `Cabal/Makefile` (only at major release on master branch)
1. Change the dependency constraints on `Cabal-syntax` and `Cabal` to the new version where they are needed in the repo (apart from the main four packages, it's things like `cabal-testsuite/cabal-testsuite.cabal` and `bootstrap/cabal-bootstrap-gen.cabal`).
    * Don't update the `custom-setup` section of `cabal-testsuite/cabal-testsuite.cabal` beyond the version of `cabal-install` used by CI.
    * Sometimes this means updating the lower bounds too, even for minor releases (to avoid issues like [#10916](https://github.com/haskell/cabal/issues/10916) and [#9833](https://github.com/haskell/cabal/issues/9833)).
1. Update the lists of GHC versions in `.github/workflows/validate.yml` and `.github/workflows/check-sdist.yml` (remember: five-year support window for GHC) and `.github/workflows/bootstrap.yml` (a few of the most recent GHCs suffice, ask on IRC/Matrix if unsure).
1. (**only for major releases**) Update the list of `SPDX_LICENSE_VERSIONS` in `Makefile`, if you haven't done already.
    1. Download the new licenses and exceptions files from `https://github.com/spdx/license-list-data/tree/main/json`. Note that you must click on each file and use the `Download raw` icon to get the JSON, otherwise you will get a web page. Rename the files to include the SPDX version (first entry in each file, or get it from the HTML version of the list).
    1. Edit `cabal-dev-scripts/src/GenSPDX.hs`, `cabal-dev-scripts/src/GenSPDXExc.hs`, and `cabal-dev-scripts/src/GenUtils.hs` to include the new SPDX version
    1. Update `templates/SPDX.LicenseId.template.hs` and `templates/SPDX.LicenseExceptionId.template.hs` to reflect the new SPDX version.
    1. Add the constructor for the new license list to `Cabal-syntax/src/Distribution/SPDX/LicenseListVersion.hs` with a `@since` annotation.
    2. Update the `Makefile` as above
    3. Run `make spdx`
    4. The usual suspects, plus `LicenseInfo`, will cause structure hash checksum failures. You will need to update `Cabal-tests/tests/UnitTests/Distribution/Utils/Structured.hs` to match the new checksums. If you prefer to do this before sending it up to CI, you must do a full validate locally.
6. Update the list of `BOOTSTRAP_GHC_VERSIONS` in `Makefile` (to match what is in `.github/workflows/bootstrap.yaml`).
7. Deal with `hackage-security`. This is a five step process:
    1. Clone `hackage-security` repository.
    2. Bump `Cabal-syntax` (and `Cabal`, if needed) dependency constraints in `hackage-security`'s cabal files.
    3. Test it locally by building `hackage-security` with the new `Cabal-syntax` (`hackage-security` repo has a `cabal.project` file, you can add `Cabal-syntax/` and `Cabal/` via `packages:` directive there or in a newly created `cabal.project.local` file). Note that `Cabal-syntax` depends on `Cabal`.
    4. Open a PR with the relevant changes; this can be merged in a speedy fashion (ask devs, and again note that it must be merged manually.) and released ([example PR](https://github.com/haskell/hackage-security/pull/309)).
    5. Wait for the release on Hackage and then update `index-state:` in `cabal.release.project` and `cabal.bootstrap.project`. 
9. Re-generate the bootstrap build plans (json files) by running `make bootstrap-jsons`. If the program errors because it did not find your global configuration file, export an environment variable (e.g. `export CABAL_CONFIG=~/.config/cabal/config`) to fix the error.
8. Open a PR with the new JSONS and updated index states (and the relevant release branch) and any other files that fix the index state and ask for volunteers to handle the fallout, if any. (needed to permit the new `hackage-security` and also any upstream fixes emerging due to testing with the new GHC)
1. Update the maximum supported ghc version, if necessary. See https://github.com/haskell/cabal/pull/11016 for an example. If it was done as part of adding support for a new ghc version (see for example https://github.com/haskell/cabal/pull/10468), now is a good time to make sure that has been backported or otherwise included in the release branch.

#### C.4 Tagging the release

1. Make tags:

    Switch to the release branch and (`x.x.x.x` below stands for the version, e.g. `3.14.1.1`)

    ```sh
    # --sign uses the default e-mail address’ key in your keyring.
    # Use --local-user=<key-id> if you want to pick another key. 
    git tag --sign Cabal-vx.x.x.x
    git tag --sign Cabal-syntax-vx.x.x.x
    git tag --sign cabal-install-vx.x.x.x
    git tag --sign cabal-install-solver-vx.x.x.x
    ```

    and only for major releases (`x.x` below stands for the major version, e.g. `3.14`)

    ```sh 
    git tag --sign Cabal-hooks-vx.x
    git tag --sign hooks-exe-vx.x
    ```

    **Note: if no package is released for a particular tag** (e.g., the hooks tag), add a description explaining the situation, e.g., like in this example tag: https://github.com/haskell/cabal/releases/tag/Cabal-hooks-v3.16.1.0. If no sane explanation can justify creating a tag or if the tags should advertise a special release (e.g., an exclusive Cabal and Cabal-syntax release without cabal-install), don't create the no-package tags, but for ordinary releases rather err on the side of consistency and have the complete set of tags so that developers know which commits go together and don't have to worry and check out different commits for different packages if not necessary.

2. Push tags to upstream, e.g.
   ```sh
   # Change `origin` with the appropriate name 
   git push origin Cabal-syntax-vxxxx Cabal-vxxxx …
   ```
**NOTE:** The branch is FROZEN once the tags have been pushed. If it becomes necessary for some reason to add additional commits, the tags must be redone and force-pushed and _all_ subsequent steps must be repeated if necessary!

#### C.5 Uploading package release candidates to Hackage

The following packages need to be uploaded to Hackage:

  - For a `Cabal` library release:
    - `Cabal-syntax`
    - `Cabal`
    - `Cabal-hooks` (note that this package is usually versioned by **major** Cabal version, so uploading it usually only required for major `Cabal` releases)

  - For a `cabal-install` release:
    - The libraries listed above (if not done already)
    - `cabal-install-solver`
    - `cabal-install`
    - `hooks-exe`

You need to build the tagerts with `--enable-documentation` (or just place `documentation: True` in your cabal config file).

We start by first uploading release candidates of all the packages, so that we can check everything is OK before proceeding.

1. Upload candidates for all the packages using (in directory `cabal/`) `cabal sdist Cabal-syntax Cabal Cabal-hooks hooks-exe cabal-install cabal-install-solver` (or with a subset of the packages), `cabal haddock --haddock-for-hackage Cabal-syntax Cabal Cabal-hooks hooks-exe cabal-install cabal-install-solver` and then `cabal upload ...` and `cabal upload --documentation ...` for each package.
1. Check that the resulting package candidates on Hackage look good:

   - check the main package pages, including version number, exported modules etc,
   - verify that the link to the release notes inside the changelog on Hackage works,
   - check that cross-package references work correctly.
2. Post the candidates to the Cabal Matrix channel to get further feedback.

#### C.6 Publishing the artifacts

The goal is to build binary artifacts from the tags created earlier, and sign and publish both the artifacts and the tagged source code. Check [SHA256SUMS and PGP handbook for cabal developers](https://github.com/haskell/cabal/wiki/Making-a-release/#sha256sums-and-pgp-handbook-for-cabal-developers) if you need help with PGP steps.

1. Wait for the release CI to finish: https://github.com/haskell/cabal/actions/workflows/release.yaml (this might have to be triggered manually: go to Action; then “Build and release/release.yaml”; “Run workflow” for the appropriate tag; wait for it to finish; then go to “Releases” and publish it).
2. Download the release artifacts: `sh scripts/release/download-gh-artifacts.sh cabal-install-v<version> <your-email>`
3. Afterwards, run the following to finalize the GitHub artifacts: `( cd gh-release-artifacts/cabal-<version> && gh release upload cabal-install-v<version> cabal-<version>-src.tar.gz SHA256SUMS SHA256SUMS.sig )`
4. Upload the artifacts to downloads.haskell.org as well: `sh ./scripts/release/upload-artifacts.sh cabal-install-v<version>"`
5. Check that the GitHub release at `https://github.com/haskell/cabal/releases/tag/cabal-install-v<version>` is fine

If you need to retag and you published a GitHub release, you have to remove the release first.

#### C.7 Publishing everything else

1. create a ghcup PR to include the new cabal release, such as https://codeberg.org/haskell/ghcup-metadata/pulls/127
   * Note 2026/09/06: GHCup moved to codeberg, but for now they still accept patches on their [GitHub repo](https://github.com/haskell/ghcup-metadata/).
   * Run the download binaries script for the version you are releasing (see above).
   * Then the snippet script for your release, e.g. `./scripts/release/create-release-metadata-for-ghcup.sh 3.16.1.0`.
   * The output is a snippet that must be added to ghcup-metadata's `ghcup-vanilla-x.y.z.yaml` (e.g. [this](https://codeberg.org/haskell/ghcup-metadata/src/branch/develop/ghcup-vanilla-0.0.9.yaml)) (use `yamllint` to validate the file).
   * Also check the [contribution section of the README](https://codeberg.org/haskell/ghcup-metadata#contributions)

1. add a new version to readthedocs (requires [edit access](https://readthedocs.org/dashboard/cabal/edit/))

    1. first [activate the relevant tag](https://readthedocs.org/projects/cabal/versions/)
    2. create a tag like 3.12.0+0 (our tags are not legal for readthedocs); check that ``stable`` points to the same revision (you can get that from the bottom of the page) as the release docs. RTD should run the build as soon as it refreshes our Git repo.

1. make a minimalist github release (not for pre-releases) **Note: make sure you do this _before_ GHA updates its images!**
    * This is normally only done for releases that include `cabal-install`

### SHA256SUMS and PGP handbook for cabal developers

We publish SHA256-checksums for every file that is a part of a release. And we sign the file with the checksums. So, to do sanity-checking around this, you need to, first, check the sums and, second, verify the signature. The first step is this:
```sh
sha256sum --check SHA256SUMS
```
Note that you need to download the `SHA256SUMS` file along with every binary that you want to check. 

Second, check the signature:

1. Obtain the key of the signatory:

   ```sh
   gpg --keyserver keyserver.ubuntu.com --search-key <dev-name-or-email-or-keyid>
   ```
   To verify it worked, you can list the ID of the key: `gpg --list-key <email-or-name>` (30 hex digits) or list the fingerprint: `gpg --fingerprint <email-or-name-or-keyd>`.

2. Verify the the signature of `SHA256SUMS`. You only need the two files: `SHA256SUMS` and `SHA256SUMS.sig`.
   
   ```sh
   gpg --verify SHA256SUMS.sig
   ```
   
   Note: if `gpg` complains about a missing key, you failed the previous step.

Important: the key ID should be a part of the release announcement.

When there is a new signatory, we *need* to sign the key, to expand our network of trust of Cabal devs. Simple steps for mutual key verifications:

1. make sure it is them (this usually involves a phone-call and a question only they can answer)
2. download each other public key
3. read aloud the fingerprints and double check them
4. `gpg --sign-key <their-key-id>`
5. `gpg --armor --export <their-key-id> > signed-key.asc.gpg`
6. send the file to them via email
7. wait for their email
8. `gpg --import <file>` this imports the new signature to your key
9. `gpg --send-keys --keyserver keyserver.ubuntu.com <your-key-id>`
10. check the signature is there on https://keyserver.ubuntu.com
 

---

* remove release notes from pre-release a couple of numbers back (not to invalidate too early people's links done not via a tag or a commit)

---

### Todo during a low-pressure release

* https://github.com/haskell/cabal/issues/8439

---

#### For pre-releases 

Cabal has two kinds of pre-releases: official and unofficial ones. When you announce a prerelease, make sure to point out which kind of prerelease you're announcing.

* Always create a Git tag for the prerelease.

* Don't publish Hackage candidates.

* Binary artifacts:

  * Official pre-releases require an entry on the `haskell.org/cabal/downloads` site directory for posterity.

  * Unofficial pre-release artifacts are hosted by Gitlab alone and will disappear at some point.

* Don't mention the release using, e.g., the github release mechanism, so that it doesn't obscure the last normal release mentioned there, but advertise somewhere.

  * For unofficial pre-release, include the ghcup commands for the 3 major artifacts (hosted on Gitlab).
  * For official ones, submit a patch for the ghcup metadata channel ([example](https://github.com/haskell/ghcup-metadata/commit/2c562f8eecdf3046bf124d27243c1303c002c3c4)). In the announcement, remind people how to get the prerelease channel set up for ghcup.

* If it's a pre-release of 3.8, make the version 3.8.0.date
  * On the Cabal downloads site or GitHub release page, name the release 3.8.1.0-rc1
  * The full release is going to be 3.8.1.0
  * The pre-release changelog is going to be included in the full-release changelog
  * Wait 1 month for the full release or another rc as needed, unless there's a reason to hurry up (in which case an unofficial pre-release makes more sense)

---

All below this line is outdated, but should be scavenged for creating a new release checklist above this line.

---

# The last content of https://github.com/haskell/cabal/wiki/Making-a-release

## Pre-work
You will need to to

 * have SFTP access to www-origin.haskell.org (ask admin@haskell.org),
 * be in the cabal group on that server (ask admin@haskell.org), and
 * be listed as a maintainer of the Cabal and cabal-install packages on Hackage (ask one of the existing maintainers).

Also ensure that you have the following setup:
  * A GPG key - for signing the release tags. Check with `gpg --list-keys`
  * GHC and the profiling libraries installed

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

## Release checklist issue template

```
Release manager: TODO. Previous checklist: TODO The [Wiki page](https://github.com/haskell/cabal/wiki/Making-a-release).

# Regressions

List all open regressions (in `master` and `3.16`)

- **TODO**

# PRs of interest

- **TODO**

# Backports

- **TODO**

# GHC concerns

- [ ] Ask GHC devs what the name of the new release is, and if they plan to further add extensions or flags 

- [ ] Is there anything else we need to sync with GHC? This is probably the last explicit ticket asking such a question for a release, so going quickly through each tickbox there may be worth the time: https://github.com/haskell/cabal/issues/9729

# Release checklist

- [x] Create a release checklist ticket @ulysses4ever

## A.1 Before the release

- [ ] Pre-flight Checks: See [Preflight checks](https://github.com/haskell/cabal/wiki/Making-a-release#c1-preflight-checks)
- [ ] Changelog generation: See [CHANGELOGS](https://github.com/haskell/cabal/wiki/Making-a-release#c2-changelogs)
  - [ ] Backport changelogs to master
  - [ ]  Bump release date
- [ ] Bump version numbers: See [Bumping version numbers](https://github.com/haskell/cabal/wiki/Making-a-release#c3-bumping-version-numbers)
  - [ ] SPDX
  - [ ] `hackage-security` update
  - [ ] re-pin index state and re-test with new `hackage-security`
  - [ ] bump copyrights
- [ ] Add latest ghc to validate and bootstrap if applicable
- [ ] Tag the release: See [Tagging the release](https://github.com/haskell/cabal/wiki/Making-a-release#c4-tagging-the-release)
- [ ] Upload release candidates: See [Uploading package release candidates to Hackage](https://github.com/haskell/cabal/wiki/Making-a-release#c5-uploading-package-release-candidates-to-hackage) 
- [ ] Publish artifacts: See [Publishing the artifacts](https://github.com/haskell/cabal/wiki/Making-a-release#c6-publishing-the-artifacts) 
- [ ] Publish everything else: See [Publishing everything else](https://github.com/haskell/cabal/wiki/Making-a-release#c7-publishing-everything-else)
  - [ ] GHCup metadata
  - [ ] Add new version to readthedocs
  - [ ] make a minimalist github release
- [ ] Tweak things as needed, merge patches to fix regressions
- [ ] Re-upload the candidates on Hackage based on the latest tag, and publish them

## A.2 After the release

- [ ] prepare a list of contributors for the release, e.g., git log --use-mailmap --pretty=format:%an Cabal-v3.6.1.0...Cabal-v3.8.1.0 | sort -u and don't forget to mention "reviewers, QA testers, devops and others"
- [ ] advertise on discourse, haskell-cafe and cabal-devel and in particular, mention:
  - How to install using ghcup
  - Changelogs
  - Fixed regression compared to the previous version
  - Regressions still unfixed
  - How great our community is and how we love and cherish collaborators
- [ ] ask kind souls to cross-post to Mastodon, Matrix (#haskell-tooling and #haskell-language-server), Discord, Twitter, Reddit. Copy the links to #hackage so that others can upvote
- [ ] Move the tickets that haven't made it to the release to the next one.
- [ ] party 🥳
- [ ] post-mortem 💀

```
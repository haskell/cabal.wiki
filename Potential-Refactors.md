## Summary

|Name|Short description|Estimated time|Estimated difficulty|Estimated risk|
|----|-----------------|--------------|--------------------|--------------|
| [UnresolvedPkgLoc](#unresolvedpkgloc) | Remove some maybes from PackageLocation, since in some places Nothing never gets used | 2-3h |2/5|2/5|

## Details

### UnresolvedPkgLoc

In ElaboratedConfiguredPackage.elabPkgSourceLocation, `RemoteSourceRepoPackage` cannot have a Nothing, but PackageLocation often has `Maybe Filepath` as `local`, leading to impossible cases like [this one](TODO) and silly code like [this one](TODO).

We should remove the maybe wherever is possible.

@fgaz attempted this refactor [here](TODO) (remember to grep for `undefined`)

Maybe PackageLocation should have _two_ type params: one for RepoTarballPackage (which can be Nothing) and one for the rest. Or just one for RepoTarballPackage.


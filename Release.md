## Requirements for versions

* The Git tag name should only contain the first three version numbers, e.g. 16.1.3. The fourth version number is used for the Git revision number with which the build was made.
* A release of a project can always be uniquely identified with the first 3 version numbers. If a project needs a new release, one of the version numbers should be increased, while the following version numbers are reset to 1. E.g. the next version of 16.1.3, could be 16.1.4, 16.2.1 or 17.1.1.
* *.vcs files are used to insert the Git commit hash for which binaries were built into the fourth version number. For this it replaces the string _GITHASH_ in these files. It is important to leave this in when updating the version numbers in the files during a release.
* When pinning builds in TeamCity during the release procedure, in the properties of the pinned build both the name of the build and the tags field should be the first three numbers of the version tag.

## Release procedure

The following steps must be performed to release Probabilistic Library:
1.	Create a branch for the release/\<version\>, where \<version\> is replaced with the version that is to be released; and switch to this branch.
```
git checkout -b release/<version>
```

Increase the version number in:
 * `version_number.ini` in `sources/`
 * `setup.py` and `.bat` files in `sources/Deltares.Probabilistic.PWrapper/`
 * `readme.md`
 * `scientific_background.tex` in `doc/`

2.	Update the version numbers in `*.vcs` files to the version that is to be released.
3.	Commit the changes.
```
git commit -m “Update version to <version>”
```
4.	Check the acceptance criteria for the release.
5.	Create a tag in Git.
```
git tag <version>
```
6.	Make pins in TeamCity, in the build and build x64 configurations for the last build of the release branch.
7.	Merge changes from release branch to the main branch.
```
git switch main
git merge release/<version>
git push
```
8.	Verify that the changes from the release branch are now also in the main branch by going through the log.
```
git log
```

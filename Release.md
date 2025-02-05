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

2.	Update the version numbers in *.vcs files to the version that is to be released.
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

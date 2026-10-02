## Requirements for versions

* The Git tag name should only contain the first three version numbers, e.g. 16.1.3. The fourth version number is used for the Git revision number with which the build was made.
* A release of a project can always be uniquely identified with the first 3 version numbers. If a project needs a new release, one of the version numbers should be increased, while the following version numbers are reset to 1. E.g. the next version of 16.1.3, could be 16.1.4, 16.2.1 or 17.1.1.
* The version info is based on the file `version_number.ini` in the folder `sources/`. The githash is inserted as the 4th number. This is done by the
cmake scripts in `sources\cmake_vn\`.
* When pinning builds in TeamCity during the release procedure, in the properties of the pinned build both the name of the build and the tags field should be the first three numbers of the version tag.

## Release procedure

The following steps must be performed to release Probabilistic Library:
1.	Create a branch for the release/\<version\>, where \<version\> is replaced with the version that is to be released; and switch to this branch.
```
git checkout -b release/<version>
```

Increase the version number in:
 * `version_number.ini` in `sources/`
 * `setup.py` and `.bat` files in `sources/Deltares.Probabilistic.Python/`
 * `__init__.py` file in `sources/Deltares.Probabilistic.Python/probabilistic_library/`
 * `PKG-INFO` in `sources/Deltares.Probabilistic.Python/probabilistic\_library.egg-info/`
 * `readme.md`
 * `scientific_background.tex` in `doc/`
 * `Deltares.Probabilistic.NetCS.nuspec` in `sources/Deltares.Probabilistic.NetCS/`
 * `Product.targets` in `utils`
 * check the notebooks (in `web/notebooks/`)

2.	Commit the changes.
```
git commit -m “Update version to <version>”
```
3.	Check the acceptance criteria for the release.
4.	Make pins in TeamCity, in the build and build x64 configurations for the last build of the release branch.
5.	Go to https://github.com/Deltares/ProbabilisticLibrary/releases and create the release based on the release branch. Add the pdf of the scientific documentation to the assets of the release, and add a link to the python wheel in TeamCity in the text for the release.
6.	Merge changes from release branch to the main branch with a pull request.
7.	Verify that the changes from the release branch are now also in the main branch by going through the log.
```
git log
```
8. upload the release to pypi.
See install_at_pypi.md for instructions to upload to pypi

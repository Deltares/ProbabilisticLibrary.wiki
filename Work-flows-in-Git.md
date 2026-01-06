## Changes in Probabilistic Library

| | | |
| --- | --- | --- |
| 1 | Issue board| Transition the issue from column `Ready` to column `In progress`. |
| 2 | Git | Create a local branch named `feature/<issue-key>_<short-description>`. |
| 3 | Git | Switch to the local branch and make the necessary changes.<br>* Make commits small and cohesive and use a descriptive commit message.<br>* Push your commits to the remote branch once you’ve reached a working and tested version of the code. This version is not necessarily the final version required to implement the issue: that might require several iterations. |
| 4 | GitHub | When all necessary changes have been pushed to the remote branch, create a pull-request for the branch. |
| 5 | Issue board| Transition the issue to column `In review`. |
| 6 | GitHub | Reviewer assigns self to the pull-request. |
| 7 | Issue board| Reviewer assigns self as reviewer to the issue. |
| 8 | GitHub | Reviewer adds comments to code at relevant lines. |
| 9 | GitHub | Reviewer closes the review with a `request for changes` or with an `approval`.<br> * If more changes are requested, go to step 3.<br> * If the changes are approved, go to *step 10*. |
| 10 | GitHub | Merge the branch into the master and delete the branch. |
| 11 | Issue board| Issue goes to column `In test`. |


## Merging changes into other software (e.g. PTK or Hydra-Ring)

| | | |
| --- | --- | --- |
| 1 | Issue board| Transition the issue to column `In progress`. |
| 2 | Git | Create two local branches named `feature/<issue-key>_<short-description>` for both Probabilistic Library and the other software. |
| 3 | Git | Make your changes on the two branches |
| 4 | Git | Commit the changes in Probabilistic Library |
| 5 | Git | Commit the changes in the other software including the changed submodule link to Probabilistic Library |
| 6 | TeamCity | Developer checks the status of the test benches of the other software. If something is wrong go back to *step 3*  |
| 7 | GitHub | Create a pull request for the changes in Probabilistic Library |
| 8 | GitHub | Create a draft pull request for the other software (as it points to a branch in Probabilistic Library) |
| 9 | Issue board| Transition the issue to column `In review`. |
| 10 | GitHub | Reviewer adds comments to both pull request. |
| 11 | Git | Update the changes with suggestions from the reviewer. |
| 12 | TeamCity | Developer checks the status of the test benches of the other software. If something is wrong go back to *step 11*  |
| 13 | GitHub | Reviewer checks the changes ; if they are fine, the pull request for Probabilistic Library is approved, otherwise go to *step 11* |
| 14 | GitHub | Merge the branch of Probabilistic Library into the master and delete the branch. |
| 15 | Git | Update the link in the other software to the master of Probabilistic Library. |
| 16 | GitHub | Change the draft pull request in an normal pull request. |
| 17 | TeamCity | Developer checks the status of the test benches of the other software. If something is wrong it may be necessarily to go back to *step 11*  |
| 18 | GitHub | Reviewer approves the pull request for the other sofware |
| 19 | GitHub | Merge the branch of the other software into the master and delete the branch. |
| 20 | Issue board| Issue goes to column `In test`. |

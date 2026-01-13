## Changes in Probabilistic Library

| | | |
| --- | --- | --- |
| 1 | Issue board| Transition the issue from column `Ready` to column `In progress`. |
| 2 | GitHub | Create a local branch named `feature/<issue-key>_<short-description>` (can be done in issue tab). |
| 3 | Git | Switch to the local branch and make the necessary changes.<br>* Make commits small and cohesive and use a descriptive commit message.<br>* Push your commits to the remote branch once you’ve reached a working and tested version of the code. This version is not necessarily the final version required to implement the issue: that might require several iterations. |
| 4 | GitHub | When all necessary changes have been pushed to the remote branch, create a pull-request for the branch. When the pull-request is created, Sonar Cloud will do an analysis on this branch. Check the results from Sonar Cloud. |
| 5 | Issue board| Transition the issue to column `In review`. |
| 6 | GitHub | Reviewer assigns self to the pull-request. |
| 7 | Issue board| Reviewer assigns self as reviewer to the issue. |
| 8 | GitHub | Reviewer adds comments to code at relevant lines. |
| 9 | GitHub | Reviewer closes the review with a `request for changes` or with an `approval`.<br> * If more changes are requested, go to step 3.<br> * If the changes are approved, go to *step 10*. |
| 10 | Issue board| Issue goes to column `In test`. <br> * If changes are requested, go to step 3.<br> * If the changes are approved, go to *step 10*.|
| 11 | GitHub | Merge the branch into the master and delete the branch. |


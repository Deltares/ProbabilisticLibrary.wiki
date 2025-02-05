| | | |
| --- | --- | --- |
| 1 | ![Jira](assets_readme/jira.png) | Transition the issue to column `In progress`. |
| 2 | ![Git](assets_readme/git.png) | Create a local branch named `feature/<issue-key>_<short-description>.`. |
| 3 | ![Git](assets_readme/git.png) | Switch to the local branch and make the necessary changes.<br>* Make commits small and cohesive and use a descriptive commit message.<br>* Push your commits to the remote branch once you’ve reached a working and tested version of the code. This version is not necessarily the final version required to implement the issue: that might require several iterations. |
| 4 | ![GitHub](assets_readme/github.png) | When all necessary changes have been pushed to the remote branch, create a pull-request for the branch. |
| 5 | ![Jira](assets_readme/jira.png) | Transition the issue to column `In review`. |
| 6 | ![GitHub](assets_readme/github.png) | Reviewer assigns self to the pull-request. |
| 7 | ![Jira](assets_readme/jira.png) | Reviewer assigns self as reviewer to the issue. |
| 8 | ![GitHub](assets_readme/github.png) | Reviewer adds comments to code at relevant lines. |
| 9 | ![GitHub](assets_readme/github.png) | Reviewer closes the review with a `request for changes` or with an `approval`.<br>* If more changes are requested, go to step 3.<br>* If the changes are approved, go to *step 10*. |
| 10 | ![GitHub](assets_readme/github.png) | Merge the branch into the master and delete the branch. |
| 11 | ![Jira](assets_readme/jira.png) | Issue goes to column `In test`. |
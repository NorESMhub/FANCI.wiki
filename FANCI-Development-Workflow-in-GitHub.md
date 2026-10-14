This page contains the standard workflow for development and/or bug fixes for the Flexible Aerosol Number and Composition Interactions (FANCI) using Github.

# Contents
- [**How to use the FANCI GitHub page**](#how-to-use-the-fanci-github-page)
- [**How to make/store revisions to your personal FANCI repository**](#how-to-makestore-revisions-to-your-personal-fanci-repository-github-fork)
- [**How to submit code changes to be included in NorESMhub/FANCI**](#how-to-submit-code-changes-to-be-included-in-noresmhubfanci)
- [**Updating CAM after a FANCI update**](#updating-cam-after-a-fanci-update)
- [**How to remove old or unused branches**](#how-to-remove-old-or-unused-branches)

## This page is a work in progress, and will likely be edited frequently over the next several weeks/months.
 Please use any recommendations here with caution until the workflow is finalized and becomes "official".

# How to use the FANCI GitHub page

The FANCI GitHub page has Code, Issues, Pull requests, Discussions, and a Wiki.

- If there is a problem with the code or with running experiments, [open an issue](#adding-an-issue-to-the-fanci-git-repository)
- To discuss the science behind FANCI, [use the discussions page](#using-the-discussions-page).
- To contribute to FANCI, including bug fixes, [open a pull request](#how-to-submit-code-changes-to-be-included-in-noresmhubfanci)

# How to make/store revisions to your personal FANCI repository (GitHub fork)

1. You will work on your fork in a clone.
If you do not already have a fork of NorESMhub/FANCI, create one. See [Working with clones](https://github.com/NorESMhub/FANCI/wiki/git-and-GitHub#working-with-clones) for an example
of the button used to create a fork.

2. If you do not already have a clone, create one:
```
% git clone https://github.com/<GitHub userid>/FANCI
% cd FANCI
% git remote add FANCI https://github.com/NorESMhub/FANCI
% git fetch --tags FANCI
```
For help setting up a new clone see [Working with clones](https://github.com/NorESMhub/FANCI/wiki/git-and-GitHub#working-with-clones).

3.  Create and checkout a branch for your work. Normally, your branch should start from the FANCI development branch:
```
% git branch <new_branch_name> FANCI/noresm_develop
% git checkout <new_branch_name>
```
unless you are specifically working on a release bug fix:
```
% git branch <new_branch_name> NorESMhub/fanci_rel1_0
% git checkout <new_branch_name>
```
or are starting a bug fix from a specific FANCI tag:
```
% git branch <new_branch_name> fanci1_0_0
% git checkout <new_branch_name>
```
where `<new_branch_name>` should describe the change you are going to make (the second argument is where that branch begins).

4.  Make modifications or changes to the branch as you see fit and run some relevant tests.

5.  Commit new changes to local git clone, e.g.:
```
% git add <new_file(s)>
% git commit -am "<description of changes>"
```
where `<description of changes>` should describe all the changes in this commit. To enter a longer commit message, omit the `m` and the `"<description of changes>"` and an editor window should open that allows you to enter a detailed message. Note that the first command is only needed if you added new files to your clone (but always take a moment to think about it as forgotten files are a common source of problems that occur during testing).  If you aren't sure what files have been added or removed, then type the command:
```
% git status
```

which will list all added, removed, and modified files, including files which are in the git repo's directories, but which are not being tracked by git itself.

6. Push changes back to personal FANCI Fork:
```
% git push <origin> <new_branch_name>
```
where `<origin>` is the name of the source repository (the default name is 'origin', you might have chosen a different name when you created the clone).

7. Run FANCI tests
You should run tests fairly frequently as you develop new code or make modifications to existing code. In particular, it is important that there is a test for your simulation -- something that tests the new feature.

Currently, FANCI is only configured to run from NorESM's atmosphere model, CAM so all tests are run from the `<cam_root>/cime/scripts` directory.

* Run an individual test:
To run an individual test, you need a test type (`<TEST>`) compset (`<COMPSET>`), a model grid (`<GRID>`), a machine (`<MACHINE>`) and a compiler (`<COMPILER>`). The `create_test` command will look like this:
```
% ./create_test <TEST>.<GRID>.<COMPSET>.<MACHINE>_<COMPILER>[.cam-<testmod>]
```
If you leave out the machine/compiler specification (`<MACHINE>_<COMPILER>`), CIME will choose a default compiler for the machine on which you are testing. However, you can only do this if you do not have any testmods.

A CAM test example is:
```
% ./create_test SMS_D_Ln9_P54.ne3pg3_ne3pg3_mg37.SecDust.olivia_gnu.cam-fanci
```
where the last field is the particular configuration and run time modifications for this test. See the [CIME manual](https://esmci.github.io/cime/) section on [testing](https://esmci.github.io/cime/versions/master/html/system_testing.html) for more details.
- Run the aux_fanci test suite:
The aux_fanci suite contains tests which use FANCI. To run it, use this form of `create_test`:
```
% ./create_test --xml-category aux_FANCI --xml-compiler nag --test-id foo --output-root <scratch_dir> --test-root <scratch_dir>
```
* To see the available tests:
```
% ./query_testlists
```
Use the `--help` option for details.

Before submitting a CAM pull request, you should also run the more extensive aux_cam_noresm test suite.

Note that the master list of CAM tests is in `<CAMROOT>/cime_config/testdefs/testlist_cam.xml` and the testmods are in `<CAMROOT>/cime_config/testdefs/testmods_dirs`.

# How to submit code changes to be included in NorESMhub/FANCI
### Opening and managing a Pull Request

1. Open a pull request. This requires several sub-steps.

- Start a new pull request. If there is an appropriate green "Compare & pull request" button, you can use that. Otherwise, find the "Contribute" dropdown and select the green "Open pull request" button.

    [[workflow_images/ContributeButton.png]]

- Make sure all four endpoints are set correctly:
    - **base repository:**: `NorESMhub/FANCI`
    - **base:**: `fanci_develop`
    - **head repository:**: `<your fork>/FANCI`
    - **compare:**: `<your PR branch>`
- Add a title for your request, along with a description of what your pull request is doing. Fill out all fields in the template while removing any template comments. Be sure to list the issue(s) which are addressed by this pull request, taking care to use the [correct syntax](https://help.github.com/en/articles/closing-issues-using-keywords).
- Select the appropriate labels for this PR (e.g., "bug fix", "enhancement")
- Select reviewers if you are able to. Otherwise, one of the FANCI maintainers will assign reviewers. They will also assign the PR to the person who will merge the PR when it is ready.
- If you are asked to make changes to your PR:
    - Make the requested changes on your branch
    - Re-run the test(s) you used to verify your work
    - Commit the changes to your branch
    - Push the commit(s) back to your GitHub FANCI fork

1. If you are able to select a reviewer, please select anyone relevant who can help review the changes, however, usually include at least @Trudigard, @sarambh, and @gold2718. These people will review the code and provide feedback. If they are unable to review or do not with to review this PR, they will take themselves off the reviewer list.

2. As reviewers provide feedback, requests for changes show up as conversations in your PR.  Allow the person making the request to hit the "Resolve conversation" button when they are happy with your changes (i.e., you should not hit "Resolve conversation" unless you are the original poster). Instead, you can add a comment to the conversation discussing your resolution.

3. When you feel you have addressed all reviewer change requests, ask all reviewers to re-review the PR. To do this, click the "Re-request review" icon (two circular arrows) to the right of each reviewer's GitHub ID in the "Reviewers" list in the upper-right of the PR page. This notifies each reviewer to re-review the code. Repeat the last step and this step until there are no more change requests.

4. After the review is complete, the person assigned to the PR should merge the code. After that, the new merge point may be tagged and the relevant CAM branch should be updated.

# Updating CAM after a FANCI update

After a FANCI update, you will also need to update CAM.

1. Create a branch of CAM in your fork (usually starting from the head of NorESMhub/fanci_develop). You may have already done this as part of your FANCI development and testing.

2. Make sure FANCI is checked out to the latest update, usually the head of NorESMhub/FANCI/fanci_develop or the latest tag.

3. Edit the .gitmodules file at the top level of CAM. Modify the `fxtag` entry under the FANCI entry to be the correct tag or hash.

4. Commit .gitmodules and src/chemistry/FANCI (and possibly other relevant CAM changes) and push to the branch on your fork.

5. Open a pull request back to NorESMhub/fanci_develop and follow similar steps to handling a FANCI PR (see above).

# How to remove old or unused branches

Once your modifications have been merged into the official CAM repo, you may have no more use for the local fork branch created to develop those modifications.  In that case, you can remove the branch both from your local cloned repo and your GitHub CAM fork:

1.   First, make sure your local repo isn't checking out the old branch, by simply checking out a different branch:
```
    git checkout <some_other_branch>
```
2.   Then, remove branch from local repo:
```
    git branch -d <branch_name>
```
3.   Finally, remove branch from personal fork repo:
```
    git push --delete <origin> <branch_name>
````
   You can also remove the branch via GitHub's [user interface](https://help.github.com/en/articles/creating-and-deleting-branches-within-your-repository#deleting-a-branch).

# Adding an issue to the FANCI git repository:

1.  Go to [FANCI's GitHub issues page](https://github.com/NorESMhub/FANCI/issues) and search the
 issue list to make sure your issue doesn't already exist.  This can also be done by going to the main FANCI GitHub page, and then selecting the issues tab:

    [[workflow_images/FANCI_issues_tab.png]]

    From there you can either scroll or use the search bar to look through the already existing issu
es, with numerous different filtering options available. For instance, by not using the `is:open` fi
lter, you can find out if this issue has been discussed and closed.

2.  If your issue doesn't already exist, then create a new one by clicking on the button:

    [[workflow_images/new_issue_button.png]]

    To the right of the search bar.  From there, add a title, a description of the bug or desired new feature.

3. Add the appropriate labels (e.g., "bug", "enhancement").
    - This is done by clicking the gear icon to the right of the **Labels** list which is to the rig
ht of the issue description section.

4. Add an assignee who will handle the issue (if you know this).
    - Adding an assignee is done by clicking the gear icon to the right of the **Assignees** list which is to the right of the issue title.

5. Once finished, submit the new issue to the FANCI issue list (by clicking on the green, "Create" button).

# Using the discussions page

To get to the discussions page, click the discussions tab from the repo.

[[workflow_images/FANCI_discussions_tab.png]]

Simply contribute to an existing discussion or start a new one by clicking the green "New discussion" button.

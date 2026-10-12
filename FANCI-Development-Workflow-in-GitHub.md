This page contains the standard workflow for development and/or bug fixes for the Flexible Aerosol Number and Composition Interactions (FANCI) using Github.

# Contents
- [**How to use the FANCI GitHub page**](#how-to-use-the-fanci-github-page)
- [**How to make/store revisions to your personal FANCI repository**](#how-to-makestore-revisions-to-your-personal-fanci-repository-github-fork)
- [**How to submit code changes to be included in NorESMhub/FANCI**](#how-to-submit-code-changes-to-be-included-in-noresmhubfanci)
- [**How to remove old or unused branches**](#how-to-remove-old-or-unused-branches)

## This page is a work in progress, and will likely be edited frequently over the next several weeks/months.
 Please use any recommendations here with caution until the workflow is finalized and becomes "official".

# How to use the FANCI GitHub page

The FANCI GitHub page has Code, Issues, Pull requests, Discussions, and a Wiki.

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
% ./create_test SMS_D_Ln9.f19_f19_mg17.FW4madSD.hobart_nag.cam-outfrq9s
```
where the last field is the particular configuration and run time modifications for this test. See the [CIME manual](https://esmci.github.io/cime/) section on [testing](https://esmci.github.io/cime/versions/master/html/glossary/index.html#testing) for more details.
* Run the aux_cam test suite:
The aux_cam suite contains several tests which cover a variety of CAM simulation types. To run it, use this form of `create_test`:
```
% ./create_test --xml-category aux_FANCI --xml-compiler nag --test-id foo --output-root <scratch_dir> --test-root <scratch_dir>
```
* To see the available tests:
```
% ./query_testlists
```
Use the `--help` option for details.

Finally, if running tests on Cheyenne, make sure to use the `qcmd` command to avoid running the test on the log-in nodes, like so:
```
% qcmd -- ./create_test <test_args>
```
where `<test_args>` are all the different `create_test` input arguments and flags described above.

Note that the master list of CAM tests is in `<CAMROOT>/cime_config/testdefs/testlist_cam.xml` and the testmods are in `<CAMROOT>/cime_config/testdefs/testmods_dirs`.

# How to submit code changes to be included in NorESMhub/FANCI
(i.e., opening and managing a Pull Request)

NOTE:  If you are developing a new physics parameterization, then please make sure to also do these same steps for the [FANCI/atmospheric_physics](https://github.com/NorESMhub/atmospheric_physics) repo, and to follow the instructions listed below in the [physics parameterization section](#how-to-add-a-new-physics-parameterization-to-cam).

1.  Update the ChangeLog describing the code changes made, as well as the results of the CAM tests.  The ChangeLog itself can be found in your local branch and/or fork here:

```
<CAM>/doc/ChangeLog
```

where `<CAM>` is the name of the local directory in which you have cloned your CAM fork.  Once your ChangeLog additions have been made, commit and push the modified ChangeLog back to your fork using the same instructions above for the source code modifications.  Please note that you do not need to run any additional tests, as long as the only file you changed is the ChangeLog itself.

2. Make sure there is an [open issue on NorESMhub/FANCI](https://github.com/NorESMhub/FANCI/issues) describing the need for your change.
    - If you are a developer, follow the [instructions for opening a new issue](#adding-an-issue-to-the-cam-git-repository). If not, contact an AMP scientist or software engineer who can work with you to open an appropriate issue.
    - Before creating the Pull Request, be sure the issue is up to date.

3. Be sure your code conforms to the [CAM Coding Standards](https://github.com/NorESMhub/CAM/wiki/CAM-Coding-Standards).

4. Open a Pull Request (PR) or work with a CAM software engineer.
    - Update the issue and indicate that your code changes are ready to be added to CAM development.

    - Go to your FANCI fork's GitHub page, and select the "Pull requests" tab:

    [[workflow_images/FANCI_PR_tab_circle.png]]

    - Create a new pull request using the "new pull request" button:

    [[workflow_images/new_PR_button.png]]

    - Set the "base repository" to "NorESMhub/FANCI", and the "base" to your branch of interest (likely "noresm_develop")
   -- IMPORTANT NOTE -- If you believe your comparison branch is not noresm_develop, please contact a CAM SE to verify that this is correct:

    [[workflow_images/PR_option_base_square.png]]

    - Set the "head repository" to your FANCI fork repo, and the "compare" to your newly created branch:

    [[workflow_images/PR_option_head_square.png]]

    - If the phrase "Able to merge" is present, then select "create pull request":

    [[workflow_images/create_PR_button.png]]

    - Add a title for your request, along with a description of what your pull request is doing. Fill out all fields in the template while removing any template comments. Be sure to list the issue(s) which are addressed by this pull request, taking care to use the [correct syntax](https://help.github.com/en/articles/closing-issues-using-keywords).
    - Select the appropriate labels for this PR (e.g., "bug fix", "enhancement")
    - To see the process that happens after you issue the request you may follow your issue on the [NorESMhub/FANCI project board](https://github.com/NorESMhub/FANCI/projects).
    - If you are asked to make changes to your PR:
        - Make the requested changes on your branch
        - Re-run the test(s) you used to verify your work
        - Commit the changes to your branch
        - Push the commit(s) back to your GitHub FANCI fork

5. If you are able to select a reviewer, please select the primary CAM software engineer (SE) who helped you during this process.  This person will perform the preliminary review before putting it out for full code review.  If there was no SE involved, do not select anyone and reviewers will be selected for you.

6. Once your PR moves up the queue and is ready for code review, you will see additional reviewers added to your PR. Please note that requests for changes show up as conversations in your PR.  The person making the request will hit the "Resolve conversation" button when they are happy with your changes, so you should not close them (i.e., do not hit "Resolve conversation" unless you are the original poster in it). Instead, you can add a comment to the conversation discussing your resolution.

7. When you feel you have addressed all reviewer change requests, ask all reviewers to re-review the PR. To do this, click the "Re-request review" icon (two circular arrows) to the right of each reviewer's GitHub ID in the "Reviewers" list in the upper-right of the PR page. This notifies each reviewer to re-review the code. Repeat the last step and this step until there are no more change requests.

8. Once the changes are complete, your PR will be put in line for an upcoming CAM tag, usually the next one.  When that slot opens, the primary CAM SE will run the CAM regression tests, fix any issues which may be uncovered and make final edits to the ChangeLog.  At this point you have two choices on how to bring back the changes made by the CAM SE to your fork.
    1. Change permissions in your CAM fork and allow the primary CAM SE write permission to your repo.  That person will then push the changes back to your fork directly.  You will be able to see the changes after this has been pushed back if you want.
    2. The CAM SE will open a Pull Request to your fork with the required changes, and you will review the changes and accept them back into your fork.

9. The CAM SE will then hit the button on GitHub to bring your changes into the CAM GitHub repository.

10.  Finally, if you are an NCAR Software Engineer, and need to bring in code changes to an official CAM branch yourself, then you must follow the [specialized CAM SE workflow](https://github.com/NorESMhub/CAM/wiki/CAM-SE-Workflows).

# How to add a new physics parameterization to CAM

CAM is currently converting its physics parameterizations to be CCPP compliant, which means if you are interested in adding a new physics process to the model there are an extra set of instructions to follow in order to ease this conversion effort.  The extra steps are as follows:

1.  Make sure your physics parameterization (named `XXX` here) is split into the following set of subroutines:

    - `XXX_init`           -> Optional subroutine for any code that should be run only once at model initialization (e.g. reading namelists).
    - `XXX_timestep_init`  -> Optional subroutine for any code that should be run at the beginning of a physics timestep (e.g. reading a file).
    - `XXX_run`            -> **Required** subroutine for the core physics code (e.g. the calculation of state tendencies).
    - `XXX_timestep_final` -> Optional subroutine for any code that should run at the end of the a physics timestep (e.g. setting surface quantities for coupling).
    - `XXX_final`          -> Optional subroutine for any code that should be run only once at model finalization (e.g. deallocation of variables).

2.  Along with the issue in NorESMhub/FANCI, also add an issue to [FANCI/atmospheric_physics](https://github.com/NorESMhub/atmospheric_physics).

3.  Create a fork of FANCI/atmospheric_physics, and then create a new branch in your fork where you'll add the physics parameterization subroutines you created in step 1.  Once that branch has been successfully pushed to your fork with the relevant changes then please open a PR to FANCI/atmospheric_physics using that branch.

4.  Add the code in your fork/branch of CAM that is needed to appropriately use the new physics subroutines in your fork/branch of atmospheric_physics.  This will require you to update the `Externals_CAM.cfg` file in CAM to make sure the "atmos_phys" external is pointing to the branch on your fork.  Once this is done open a second PR to NorESMhub/FANCI.

If you are unclear about how to actually do any of these specific steps, please read the sections above, and note that all of the same steps that are listed for NorESMhub/FANCI can also be done in FANCI/atmospheric_physics.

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
 issue list to make sure your issue doesn't already exist.  This can also be done by goin
g to the main FANCI GitHub page, and then selecting the issues tab:

    [[workflow_images/FANCI_issues_tab.png]]

    From there you can either scroll or use the search bar to look through the already existing issu
es, with numerous different filtering options available. For instance, by not using the `is:open` fi
lter, you can find out if this issue has been discussed and closed.

2.  If your issue doesn't already exist, then create a new one by clicking on the button:

    [[workflow_images/new_issue_button.png]]

    To the right of the search bar.  From there, add a title, a description of the bug or desired ne
w feature.

3. Select a project (or projects) for the issue, with the project denoting which branch(es) the issu
e is associated with.
    - This is done by clicking the gear icon to the right of the **Projects** list which is to the r
ight of the issue description section.

4. Add the appropriate labels (e.g., "bug", "enhancement").
    - This is done by clicking the gear icon to the right of the **Labels** list which is to the rig
ht of the issue description section.

5. Add an assignee. Unless you already know which CAM SE will be working on this issue, add the CAM
SE in charge of scheduling (currently Cheryl Craig - github ID cacraigucar) to the issue.
    - This step is very important as it will be the hand-off of your issue to one of the CAM softwar
e engineers for it to be added to the integration schedule.
    - Adding an assignee is done by clicking the gear icon to the right of the **Assignees** list wh
ich is to the right of the issue title.

6. Once finished, submit the new issue to the FANCI issue list (by clicking on the green, "Create" button).

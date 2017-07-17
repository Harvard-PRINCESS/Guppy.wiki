### Barrelfish Fork and Guppy

#### BARRELFISH FORK

The only code we will be putting in here is stuff we want to upstream in ETH Barrelfish. This should not include Princess-specific tools unless they are useful for general Barrelfish purposes. Note that upstreaming requires submitting a pull request to ETH. No single pull request should contain many commits. Therefore we should be selective about what we push to our Barrelfish Fork.

#### GUPPY

We will maintain the following Guppy branches:

- master
- dev
- personal work on "feature branches"

**master is strictly reserved for "I would demo this code for Lincoln Labs"**. Please commit with informative tags.

Question RE feature branch naming conventions: personal feature branch names should be of the form *personID-featureID* (e.g. mark-ARMv8build or crystal-x86_64-trapframe)

### Workflow for integrating changes on dev while you are working on your branch (common situation)

- git status # make sure you are on your branch, and that you have committed/pushed any changes  
- git merge dev # this will put any changes that have happened in dev on top of your branch, and is effectively a local commit
- This may open up the Nano text editor instead of vim. Save the commit message with "control+x", then "y", then "enter")
- git push # or more specifically, git push origin branchname
- now your branch should have updated dev code + your branch's work
- hopefully the changes in dev do not touch the same code as your branch work. If they do, the merge step should be done with care, and merge conflicts should be resolved such that your branch ends up in whatever state you would like it to (remember this won't affect dev until you do a pull request later)

### Workflow for moving personal work to dev

- We will submit pull requests from feature branches to dev
- There is a checklist of things to do *before submitting* a pull request from feature to dev (see below)
- There is also a checklist for *approving* someone's pull request from feature to dev (see below)
- You **cannot** accept your own pull request.

### Checklist for submitting pull request from feature to dev branch
- run set of basic user programs (TBD) on all arch/platform combos known to run
- TODO: how does a submitter choose who to assign as a reviewer?
- TBD

### Checklist for approving pull requests from feature to dev branch
- TODO: should a reviewer have to checkout the branch and confirm that tests pass? Hopefully the answer is no.
- TBD

### How to create a branch:

- git pull (from dev)
- *make some changes*
- git checkout -b new-branch-name (use -b only first time to create branch)
- git add *files*
- git commit -m *message*
- git push origin new-branch-name (assuming origin is Guppy repo)


### How to grab someone's feature branch:
- git checkout branchname
- git fetch -a
- git pull origin branchname (assuming origin is the Guppy repo)

### MISC.
- Guppy master does not have the source tree in it at the moment.
- how will the checklists for submitting/reviewing pull requests from dev to master differ from feature to dev?
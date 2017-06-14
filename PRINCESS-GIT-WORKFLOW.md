### Overview of Princess Code Repos: Barrelfish Fork and Guppy.

#### BARRELFISH FORK

The only code we will be putting in here is stuff we want to upstream in ETH Barrelfish. This should not include Princess-specific tools unless they are useful for general Barrelfish purposes. Note that upstreaming requires submitting a pull request to ETH. No single pull request should contain many commits. Therefore we should be selective about what we push to our Barrelfish Fork.

#### Guppy

**We will maintain the following Guppy branches:**

- master
- dev
- personal work on "feature branches"

**master is strictly reserved for "I would demo this code for Lincoln Labs"**

Question RE feature branch naming conventions: personal feature branch names should be of the form *personID-featureID* (e.g. mark-ARMv8build or crystal-x86_64-trapframe)

**We will move personal work to dev in the following way:**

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

### How to grab someone's feature branch:
- git checkout branchname
- git fetch -a
- git pull origin branchname (assuming origin is the Guppy repo)
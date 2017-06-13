As we discussed, a typical dev workflow (at this point) involves:
- git pull  
- *make some changes*
- git checkout -b new-branch-name (use -b only first time to create branch)
- git add *files*
- git commit -m *message>=*
- git push origin new-branch-name

At https://github.com/Harvard-PRINCESS/repo-name, you can view files and revision history for a given branch by selecting it from the branch dropdown menu . Next to that, there is a pull request button for merging your branch with master.

**NOTE: DO NOT SEND PULL REQUESTS DIRECTLY TO THE BARRELFISH REPO.  **  
It doesn't seem that we have created our two-layer "dev" and "princess barrelfish master" structure yet, have we?
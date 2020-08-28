## Steps to sync fork with upstream:
1. `git remote add upstream https://github.com/xerial/sqlite-jdbc.git`
2. `git fetch upstream`
3. `git checkout master`
4. `git merge upstream/master`

[Detailed Instructions](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork)
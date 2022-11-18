## Steps to update IPC version:
1. Ensure master is [synced with latest upstream](https://github.com/ipconfigure/sqlite-jdbc/wiki/Syncing-Fork-with-Upstream)
2. Create a new IPC Release branch off of the most recent xerial-sqlite release tag
```
git checkout 3.39.4.1
git checkout -b 3.39.4.1-ipc
```
3. cherry-pick commit
```
git cherry-pick 2d57a1e35c631860704cfab4dc291cc3438032bf
```
4.  Update the version number in the `pom.xml` file.

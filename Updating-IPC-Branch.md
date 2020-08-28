## Steps to update IPC version:
1. Ensure master is [synced with latest upstream](https://github.com/ipconfigure/sqlite-jdbc/wiki/Syncing-Fork-with-Upstream)
2. `git checkout master`
3. `git checkout -b <version>-ipc <version>`
4. `git checkout -b <branch_name>`
5. cherry-pick commit or merge branch
    * `git cherry-pick a784e7817258e51eb677318db6da4d14cd531bea`
    * `git merge ipc-remove-sync-nativedb`
5.  Resolve merge conflicts and add the changes
    * Remove all `synchronized` keywords in NativeDB.java
7. Make PR of `<branch_name>` into `<version>-ipc` 
8. Tag branch with `<version>-ipc`

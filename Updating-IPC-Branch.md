## Updating IPC Branch
* Ensure master is [synced with latest upstream](https://github.com/ipconfigure/sqlite-jdbc/wiki/Syncing-Fork-with-Upstream)
* `git checkout master`
* `git checkout -b <version>-ipc <version>`
* `git cherry-pick a784e7817258e51eb677318db6da4d14cd531bea`
* Resolve merge conflicts and add the changes
    * Remove all `synchronized` keywords in NativeDB.java
* `git cherry-pick --continue`
* `git push` 


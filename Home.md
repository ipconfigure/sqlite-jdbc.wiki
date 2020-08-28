# Welcome to the sqlite-jdbc wiki!

## Steps to update sqlite-jdbc in Fusion
1. [Sync with upstream](https://github.com/ipconfigure/sqlite-jdbc/wiki/Syncing-Fork-with-Upstream)
2. [Create new version branch with cherry-picked commit](https://github.com/ipconfigure/sqlite-jdbc/wiki/Updating-IPC-Branch)
3. [Build source .jar files](https://github.com/ipconfigure/sqlite-jdbc/wiki/Building-IPC-Branch)
4. Move .jar files to /fusion_binary_repo/libs in google drive
5. `rclone sync` local /fusion_binary_repo
6. Update version in /fusion/server/build.gradle
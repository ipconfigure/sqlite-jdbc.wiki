# Welcome to the sqlite-jdbc wiki!

### Why does this repo exist?
* Removal of `synchronized` key word yields faster performance for requests
    * semi-scientific statement
* Results of performance testing with the original plugin and the forked version:
    * 10 threads, 100 concurrent requests

    | Plugin        | Avg. time taken for test (sec) |
    | ------------- | ------------------------------ |
    | original      |  18.6                          |
    | forked        |  7.8                           |

## Steps to update sqlite-jdbc in Fusion
1. [Sync with upstream](https://github.com/ipconfigure/sqlite-jdbc/wiki/Syncing-Fork-with-Upstream)
2. [Create new version branch with cherry-picked commit](https://github.com/ipconfigure/sqlite-jdbc/wiki/Updating-IPC-Branch)
3. [Build source .jar files](https://github.com/ipconfigure/sqlite-jdbc/wiki/Building-IPC-Branch)
4. Move .jar files to /fusion_binary_repo/libs in google drive
5. `rclone sync` local /fusion_binary_repo
6. Update version in /fusion/server/build.gradle
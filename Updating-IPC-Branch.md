## Steps to update IPC version:
1. Create a new IPC Release branch off of the most recent xerial-sqlite release tag
```
git fetch upstream
git checkout 3.39.4.1
git checkout -b 3.39.4.1-ipc
```
3. cherry-pick commit
```
git cherry-pick c810a937c9dd98568fc7a3c7a2fcc4053f1d2d7d
```
4.  Update the version number in the `pom.xml` file.

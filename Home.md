# Welcome to the sqlite-jdbc wiki!

## Steps to update sqlite-jdbc in Fusion
1. Sync with upstream
2. Create new version branch with cherry-picked commit
3. Build source .jar files
4. Move .jar files to FUSION_BINARY_REPO in google drive
5. rsync local FUSION_BINARY_REPO
6. Update version in /fusion/server/build.gradle
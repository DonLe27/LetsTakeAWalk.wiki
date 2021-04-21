### Installation
Install Git, git-lfs, and Github Desktop:
1. https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
2. https://git-lfs.github.com/
3. https://desktop.github.com/

### Ensure git-lfs is working properly
git lfs ls-files
**If it doesn't work, make sure git lfs is installed**

git lfs install
### Normal Flow
1. Pull from origin on branch **main**
2. Create a new feature branch
3. Make changes
4. Commit changes
5. Make pull request
6. Merge pull request
7. Move back to branch **main** and repeat
8. (optional) delete feature branch on local and remote repositories

#### If there is a conflict
1. Move to branch **main**
2. Pull from origin
3. Open in Unity to decide which changes you want to keep
4. Open command prompt
4. git merge **feature_branch**
5. Open unity to edit changes
6. Commit and push to origin

### Automatic merge fails
1. **to keep the changes from origin**: git checkout --ours conflicting_files.js
2. **to keep the changes from your feature**: git checkout --theirs conflicting_files.js


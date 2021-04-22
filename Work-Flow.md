### Installation
Install Git, git-lfs, and Github Desktop:
1. https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
2. https://git-lfs.github.com/
3. https://desktop.github.com/

### Ensure git-lfs is working properly
Open git bash or terminal if you are a Mac user
![image](https://user-images.githubusercontent.com/43871876/115777022-a9c3b100-a369-11eb-943d-70b5210f5517.png)
Inside the git bash or terminal run these two commands. 
1. git lfs install
2. git lfs ls-files

There should be a stream of output that is similar to this:
`
cbdae1409d * Assets/BrokenVector/LowPolyTreePack/Models/Tree Type0 01.dae
2791c3c1cb * Assets/BrokenVector/LowPolyTreePack/Models/Tree Type0 02.dae
e303c575a3 * Assets/BrokenVector/LowPolyTreePack/Models/Tree Type0 03.dae
20f1fe75ed * Assets/BrokenVector/LowPolyTreePack/Models/Tree Type0 04.dae
ec5b81f2ad * Assets/BrokenVector/LowPolyTreePack/Models/Tree Type0 05.dae
e38ee9bcc4 * Assets/BrokenVector/LowPolyTreePack/Models/Tree Type0 06.dae
a433c371a1 * Assets/BrokenVector/LowPolyTreePack/Models/Tree Type1 01.dae

...
`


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


### This wiki is a simplified guide to get started with Git.

- Use the program called `Git Bash` on Windows to interact with GitHub. Not powershell or command prompt.


#### If you have the project cloned in your machine and want to work with it, read the following:

1. The master branch is the "production branch" so this is protected. This means no one can `push` to master branch. (We do this so nobody can push whatever they want. A bad actor can delete everything from master if not protected.)
2. To make changes to a project, for example new feature or bug fixed, create your own new branch with command `git checkout -b <new-branch-name>`
3. After you make changes, you need to commit and push to the branch.

`git add .` (Adds all the changes)

`git commit -m '<Commit message>'` (Message explaining the changes)

`git push --set-upstream origin <new-branch-name>` (push to branch)

And you're done with command line.

Next, go to github.com and open the respective repository, and navigate to the tab `Pull Requests`, and create pull request with your branch. This way, other collaborators will do a `Code Review` and approve/decline/request changes as required. This will protect the code base as described above.


![Screenshot_20191001_123636](https://user-images.githubusercontent.com/9460504/65955280-1570c100-e448-11e9-8bb1-5368b160f702.png)






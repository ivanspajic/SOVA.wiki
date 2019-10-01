### This wiki is a simplified guide to get started with Git.

- Use the program called `Git Bash` on Windows to interact with GitHub. Not powershell or command prompt.


#### If you have the project clone in your machine, read the following:

1. The master branch is the "production branch" so this is protected. This means no one can `push` to master branch. (We do this so nobody can push whatever they want. A bad actor can delete everything from master if not protected.)
2. To make changes to a project, for example new feature or bug fixed, create your own new branch with command `git checkout -b <new-branch-name>`
3. After you make changes, you need to commit and push to the branch.

`git add .` (Adds all the changes)

`git commit -m '<Commit message>'` (Message explaining the changes)

`git push --set-upstream origin <new-branch-name>` (push to branch)






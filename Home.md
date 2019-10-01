-----------------------------------------
# Table of contents
1. [Introduction](#this-a-simplified-guide-to-get-started-with-git)
2. [Why Git?](#why-git-)
3. [Why does the master branch of this project protected?](#why-does-the-master-branch-of-this-project-protected-this-means-no-one-can-push-to-master-branch-%EF%B8%8F)
4. [Creating new repository](#create-a-new-repository-for-a-new-or-existing-project)
5. [Collaborate on an existing project?](#want-to-collaborate-on-to-an-existing-project-)
6. [Ready to contribute?](#ready-to-contribute-to-the-project)

-------------------------------------

# This a simplified guide to get started with Git.

GitHub is only a front-end to underlying system called Git.
GitHub, GitLab, Bitbucket and others implements Git which is a distributed version-control system for tracking changes in source code during software development.

## Why Git? 🤔
- Allows 2 or more developers work on the same project without being on the same room.
- Keeps full history in case of things going wrong. (Easy roll back on stable working condition.)
- Keep track of which developer added/changed/removed what part of the project.
- Industry standard. 🎯
- ....and many more.

## Why does the `master` branch of this project protected? (This means no one can `push` to master branch 🙅‍♀️⛔)
- Allows developers to work and experiment on their own branch and not disturb the "master" project for anyone else.
- Enables Code Reviews which helps to share knowledge and also find errors on code requesting to merge with master. 🤓 
- When 2+ works together, there's a high chance of multiple developers making change in the same thing. Once you `push` those changes to master, it messes up for everyone else. (A bad actor can delete everything from master if not protected.) 🙅‍♂  

## Create a new repository for a new or existing project?
Use the GitHub GUI to create a repository and it will guide you through the whole step.

## Want to collaborate on to an existing project? 👩‍💻
Clone the project on to your computer using the command `git clone https://link-to-project` using `Git Bash` on Windows. (You can use `git` from Command line or PowerShell only if you set up the environment variables.)

Get the link to the project using the green button: (You can also "Download ZIP" if that's more convenient)

<img src=https://user-images.githubusercontent.com/9460504/65993242-20037880-e491-11e9-80f2-e749ccbbcf5e.jpg>

## Ready to contribute to the project?

1. Make sure you have the latest version of the project using the command `git pull origin master`
2. Create a new branch with command `git checkout -b new-branch-name`
3. After you make changes, you need to commit and push to the branch. 💪 

```
git add .                                (Adds all the changes)

git commit -m '<Commit message>'         (Short message explaining the changes)

git push                                 (will output the correct command to run which pushes to branch)
```
And you're done with command line. 🚀 

Next, go to github.com and open the respective repository and you'll see a yellow message box.
- Click on "Compare and pull request" where you can describe what your code is supposed to do.
- Once you create a pull request(PR), ask one of the contributors to do a `Code Review` where s/he can appprove or request changes to your branch. 🥇 
![image](https://user-images.githubusercontent.com/9460504/65994323-57732480-e493-11e9-983e-d85f87fa00a8.png)





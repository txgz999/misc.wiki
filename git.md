##### Books and Resources
* [Pro Git](https://git-scm.com/book/en/v2)
  * [1.3 Getting Started - What is Git?](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)
* http://atlassian.com/git/tutorials
* https://stackoverflow.com/questions/8198105/how-does-git-store-files

##### Working with Local Repository from Command Line
git commands: add (stage), branch, checkout, clone, commit, init, log, merge, push, restore, rm, status

* within current branch: add, checkout, commit, init, restore, rm, status
* within a repository: branch, merge, log
* across repositories: clone, push

We can use git with local repository alone without having a shared repository. I believe git is installed on my machine as part of the Visual Studio Code installation. I can run git commands from command line.
```cmd
git
git —-version
```

To add version support to a folder, we first navigate to that folder in command line, then run
```cmd
git init
```
A .git sub folder is created. This sub folder becomes a git local repository. The repository contains version control for files in the main folder in a compressed database. The main folder contains the current version of the files for user to work.

```cmd
git status
```
This command tells if any file in the folder changed or any untracked file exists. At the beginning, all files are untracked.

To add an existing file, say hello.txt, into git, run
```cmd
git add hello.txt
```
first, which adds this file to the stage area (called index), a place that records what to be included in the next commit. Then run
```cmd
git commit -m "this is a test"
```
to saves the changes from the stage area to the local repository. Notice that the commit message needs to be in double quotes. If we want to revise the commit message for the commit we just made, run
```cmd
git commit —-amend -m "this is a bug fix"
```
Running this command does not create a new commit, it only modify the commit message for the previous commit.

After the commit, the stage area is cleared up. If we modify the file and want to commit again, we need again to run `git add` first before running `git commit`. Actually `git add` is a synonym of `git stage`, see https://stackoverflow.com/questions/34175799/differencies-between-git-add-and-git-stage-command. So we can instead use the latter if preferred.

The following commands show all commits in this folder, and all commits regarding one particular file, respectively:
```cmd
git log
git log hello.txt
```

Another useful command is `git restore`. It is similar to `Undo Pending Changes` in Visual Studio. It rollback the local file to the latest version stored in the git local repository.

```cmd
git branch test1
```
creates a new branch. To switch to work on that branch, use
```cmd
git checkout test1
```
Then the work folder contains the content of the test1 branch. If we then checkout master, then the content of the work folder changes immediately to contain the content of the master branch. To delete a branch, use
```cmd
git branch -d test1
```
After we work on a branch, we may want to merge the changes back to the master branch (or another branch). We need to make all changes in the current branch (test1) are committed, then call `git checkout master` to switch to the master branch, then call
```cmd
git merge test1
```
Sometimes merge cannot be done automatically, for example, when there are changes for the same file in both branches. Git would modify the file in the work folder to contains Chang’s from both places. Then we can edit that file to resolve conflicts manually. After that file contains the content we want, call add then call commit to put it in the current branch of the repository.

Use
```cmd
git clone gittest gittest1
```
to create a new repository gittest1, copied from the existing repository gittest (called origin). Not every branch is copied. Only the checkout/current/active one is copied. Say I last checked out the test1 branch in gittest repository, then only test1 is copied to the new repository. Then we can work on this local branch independently. If we want to push the local changes back to the test1 branch, call
```cmd
git push
```
Notice when we push the changes from gittest1/test1 to gittest/test1, the latter cannot be checked out at that time, so we need to checkout master in gittest first.

![Working tree, staging area, and Git directory](https://git-scm.com/book/en/v2/images/areas.png)

##### Stage, Commit and Push

![](https://i.stack.imgur.com/MgaV9.png)

https://stackoverflow.com/questions/2745076/what-are-the-differences-between-git-commit-and-git-push

Why do we need stage?
> For example, let's say you have a feature partially finished. It's in a stable state, passes all the tests, and could go into production, but you have more work to do on it. You could stage all your changes and then continue to work on the feature.
>
> Later, you'll have the option to just commit what you staged (and push that commit to the remote repository) or to add your new changes to your staging area and then commit that all at once, or to undo just your new changes and revert your working directory to the state it was in when you staged your changes.

* https://softwareengineering.stackexchange.com/questions/119782/what-does-stage-mean-in-git

VS Code gives user an option to automatically stage all changes and commit them directly.
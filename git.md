Git is a version control system, which can be downloaded from https://git-scm.com/downloads.

### Working with Local Repository from Command Line

git commands: add, branch, checkout, clone, commit, init, log, ls-tree, merge, mv, push, reset, restore, revert, rm, show, stash, status

* working within current branch: add, commit, diff, init, log, ls-tree, mv, reset, restore, revert, rm, show, stash, status
* working across branches within a repository: branch, checkout, diff, log, merge, status
* working across repositories: clone, fetch, pull, push, remote

We can use git with local repository alone without having a shared repository.
```cmd
git
git —-version
```

To add version support to a directory (which we call working directory below), we first navigate to that directory in command line, then run
```cmd
git init
```
A .git sub directory is created. This sub directory becomes a git local repository. Here the word local means not just the repository is in the local machine, it is inside the working directory. This repository contains version control for files in the working directory in a compressed database. The working directory contains the current version of the files for user to work.

It is possible that certain files or sub directories in the working directory should not be under version control, one such example is the compiled files. To avoid showing them up in various git commands or adding them to git by mistake, we better explicitly indicate to exclude these files/directories from git control. We can do that by creating a file .gitignore to list these files and directories. Notice this file itself should a tracked file. We call all the tracked files and sub directories in the working directory together a working tree.

##### Working in the current branch
To add an existing file, say hello.txt, into git, run
```cmd
git add hello.txt
```
first, which adds this file content to the staging area (called index), a place that records what to be included in the next commit. Notice what is added to the staging area is not just file name but file content, which means if we modify the file again after adding it to staging area, we need to call `git add` again if we want to include the new content in the next commit. Then run
```cmd
git commit -m "this is a test"
```
to saves the changes from the staging area to the local repository. Notice that the commit message needs to be in double quotes. If after commit, we realize some this commit did not include all we want to commit or simply the previous commit message contains a typo, we can amend that commit without creating another commit, simple add changes to the staging area, then run
```cmd
git commit —-amend -m "this is a bug fix"
```

The following commands show commit history of the working tree and the commit history of one particular file, respectively:
```cmd
git log
git log hello.txt
git log --oneline
git log --oneline hello.txt
```
Notice that each commit has a commit number that is used when we want to refer to this commit in a git command. For long commit history, the command line only shows the last few commits, press enter to see more history, and press q to exit the display mode. The commit history can also be shown in a more compact way using `git log —-oneline`, even the commit number is displayed in a short version there. Use `git show` with a commit number to see what changes are made in that commit, and `git ls-tree` with a commit number to see what files are included in that commit, even if there is no change to some of these files in that commit.

After calling `commit`, the stage area is in sync with the latest commit in the repository. It is not empty as we may imagine, see the discussion in https://stackoverflow.com/questions/52044294/git-commit-will-move-copy-files-from-staging-area-to-local-branch. If we modify the file and want to commit again, we need again to run `git add` first before running `git commit`. `git stage` is a synonym of `git add`, see https://stackoverflow.com/questions/34175799/differencies-between-git-add-and-git-stage-command. So we can instead use the former if preferred.

The command
```cmd
git status
```
tells if any file in the working tree has been changed after the last commit or after adding it to the staging area, and if any untracked file in the working directory exists except those listed in .gitignore. `git status —-short` gives a more compact result. In the short format, each file is listed in one line, with the first letter indicates the status of the file in the staging area, and the second letter indicates the status of the file in the working tree, see https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository. At the beginning all files are untracked.

So tracked files are stored in three places:
1. working tree: 1 copy
1. staging area: 1 copy
1. repository: multiple copies

Unless explicitly stated, 3 below means the latest commit in 3:
* 1 => 2: use `add` with file name. Use `add *` to apply to all files
* 2 => 3: use `commit`
* 1 <= 2: use `checkout` or `restore`. Use `checkout *` or `restore *` to apply to all files
* 2 <= 3: use `reset` with file name. 1 is not affected. Use `reset` without file name means apply to all files
* 1&2 <= 3: `checkout head` with file name. Use `checkout head *` to apply to all files
* 1&2 <= a commit: `checkout` with the commit number and file name. Use it with the commit number and * to apply to all files

Use `git diff` to find the differences between the working tree, the staging area, and all commits in the repository:
```cmd
git diff head
git diff head hello.txt
git diff 85125aa 3effd83
git diff 85125aa 3effd83 hello.txt
```
where numbers above represent commit numbers. In summary,
* compare working copy with staging area: `git diff`
* compare working copy with latest commit: `git diff head`
* compare staging area with latest commit: `git diff —-staged`
* compare working copy with commit 85125aa: `git diff 85125aa`
* compare stage area with commit 85125aa: `git diff —-staged 85125aa`
* compare latest commit with commit 85125aa: `git diff 85125aa 3effd83`
* compare commit 85125aa with commit 3effd83: `git diff 85125aa 3effd83`

The option `--staged` above means the staging area, and is equivalent to `--cached`.

Stash (隐藏) is another useful feature. When we call
```cmd
git stash
```
All tracked files are recorded to a separate place called a stash. The working tree is refreshed with the last committed content. Call `git stash apply` to apply the content in the stash to the working tree, which causes a merge of current content and stashed content. Call `git stash list` to see all stashes. Each stash has an index number based on the order these stashes were created, and the latest one has index number 0. We can supply an index number when calling `git stash apply` to bring any particular stash back to the working tree. If we simply want to throw away changes in the working tree after the stash is created, then we can avoid the merge by deleting the working tree first before calling `git stash apply`.

A stash does not include the staging area when it is created. Therefore when we apply it back to the working tree, the current staging area is not affected.

To rename a file or delete a file use
```cmd
git mv currentfilename newfilename
git rm filename
```
These commands affect both working tree and staging area, so there is no need to rename or delete file in file system first. But if we do rename or delete file outside git, we still have to inform git using the commands above.

##### Working across branches in a repository

When we call `git init`, a branch named master is created automatically. If we want to create a new branch, say b1, use
```cmd
git branch b1
```
When a new branch is created, all commit history is copied from the current branch.

To switch to work on that branch, use
```cmd
git checkout b1
```
Then the changes we make in the working tree, and `add` and `commit` apply to the b1 branch. If we then checkout master, then the content of the working tree is refreshed automatically to contain the content of the master branch. Untracked files in the working directory are not affected. To delete a branch, use
```cmd
git branch -d b1
```
After we work on a branch, we may want to merge the changes back to the master branch (or another branch). We need to commit all changes in the current branch (b1), then call `git checkout master` to switch to the master branch, then call
```cmd
git merge b1
```
A merge creates a commit on the current branch with a default commit message. We can supply an explicit message if necessary: `git merge b1 -m "Merge b1 into master"`.

Sometimes merge cannot be done automatically, for example, when there are changes for the same file in both branches. Git would modify the file in the working tree to contain changes from both places. Then we can edit that file to resolve conflicts manually. After that file contains the content we want, call `add` then call `commit` to put it in the current branch of the repository.

When we merge a branch to another, the commit history of the branch merged in is merged to the commit history of the current branch.

Comparing branch with stash, stash does not hold history. Two stashes cannot be merged. Stash is just a snapshot of the working tree, so we can recover them back. Consider when we switch branch, the working tree is refreshed by the content of the branch that becomes current. Then how can we prevent the lose of the current not committed changes? For this purpose, git requires us either commit or stash the current changes before allowing us to switch branch.

Stash is created from the current content of the files tracked in the current branch in the working tree, so its content depends on the branch that was current when the stash was created. Once created, a stash belongs to the repository not to a particular branch. We can apply a stash to the working tree no matter if the current branch is the same as the one when the stash was created.

##### Working across repositories

Use
```cmd
git clone r1
```
to create a new repository with the same name as r1 as a subfolder of the current folder, copied from the existing repository r1 (including path), which is called origin of the new repository. Alternative use
```cmd
git clone r1 r2
```
to create a new repository r2. Then we can work on this local branch independently. Not every branch of the origin is copied. Only the checkout/current/active one is copied. The commit history of that branch is also copied. Say I last checked out the b1 branch in r1, then only b1 is copied to r2. So in our example, r2 contains no master branch, only the b1 branch. 

If we want to push the local changes made in r2 back to r1, call
```cmd
git push
```
Notice when we push the changes from r2/b1 to r1/b1, the latter cannot be checked out at that time, so we need to checkout another branch, say master, in r1 first.

If we want to work on a git project in a remote git server, we can use create a local repository and working tree using `git clone`:
```cmd
git clone <remote repository url>
```
If we already have a local repository, want to host it to a remote git server. After creating a project on that server, run
```cmd
git remote add origin <remote repository url>
```
Either way establishes the relationship between local repository and remote git server
```cmd
git push -u origin
```
This command pushes the current branch. If we want to push all branches, use the `-all` option.

The `log` command discussed can be used to display the commit history of the current branch, the commit history of one particular file in the current branch, the commit history of a branch, and the commit history for all branches, respectively, as below:
```cmd
git log
git log hello.txt
git log b1
git log —-branches
```

There is a concept called **fork** not existing in git, but is supported by many git repository hosting services like GitHub and GitLab. We can fork someone’s repository to get a repository of our own in that hosting service with same content then clone the forked repository to local to work on. To our local repository, the forked remote repository is its **origin***, and the remote repository we forked from is called **upstream**. For details, see https://stackoverflow.com/questions/9257533/what-is-the-difference-between-origin-and-upstream-on-github. 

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

###### IDE Support
* Android Studio
  * https://javapapers.com/android/android-studio-git-tutorial/
  * https://code.tutsplus.com/tutorials/working-with-git-in-android-studio--cms-30514
* Visual Studio 2017: https://docs.microsoft.com/en-us/azure/devops/repos/git/gitquickstart?view=azure-devops&tabs=visual-studio
* Visual Studio Code: https://code.visualstudio.com/docs/editor/versioncontrol

##### Books and Resources

* Pro Git
  * 1.3 Getting Started - What is Git?
* http://atlassian.com/git/tutorials
* https://stackoverflow.com/questions/8198105/how-does-git-store-files
* http://gitbook.liuhui998.com/index.html
* https://medium.com/@lucasmaurer/git-gud-the-working-tree-staging-area-and-local-repo-a1f0f4822018
* https://about.gitlab.com/images/press/git-cheat-sheet.pdf
* https://m.youtube.com/watch?v=SWYqp7iY_Tc

##### Useful cmd commands

* cd, cls, del, dir, mkdir, more/type, rename
* to create a new file named my.txt: type nul > my.txt
* code
* q

##### Tips
* create .gitignore from the Windows Explorer: enter the name as .gitignore.
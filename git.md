##### Working with Local Repository
We can use git with local repository alone without having a remote shared repository. I believe git is installed on my machine as part of the Visual Studio Code installation. I can run git commands from command line.
```cmd
git
git —-version
```



##### Stage, Commit and Push

![](https://i.stack.imgur.com/MgaV9.png)

https://stackoverflow.com/questions/2745076/what-are-the-differences-between-git-commit-and-git-push

Why do we need stage?
> For example, let's say you have a feature partially finished. It's in a stable state, passes all the tests, and could go into production, but you have more work to do on it. You could stage all your changes and then continue to work on the feature.
>
> Later, you'll have the option to just commit what you staged (and push that commit to the remote repository) or to add your new changes to your staging area and then commit that all at once, or to undo just your new changes and revert your working directory to the state it was in when you staged your changes.

* https://softwareengineering.stackexchange.com/questions/119782/what-does-stage-mean-in-git

VS Code gives user an option to automatically stage all changes and commit them directly.
Oftentimes, one might write a module for in-house use, and polish it up over time until it becomes something useful for wider audiences. At this point, it may make sense for inclusion in a module collection, either in the standard distribution or in the [[Third Party Modules]] collection.

Extricating the module from your Git history may seem daunting, but may be desirable to showcase the process your module went through to get to the point it is at today.

# Separating your Module
In order to the history of your module's development into a collection's Git history, you will need to isolate its history into a seperate branch that we will call `module_branch`. How to do this depends on whether your module is a file or an entire directory.

## As a Directory
Splitting directories off from repositories is a common-enough task that the command `git subtree` was added in version `1.7.11`. You can use the command `git subtree split --prefix /module/path --branch module_branch` to create a new orphan branch `module_branch` that contains only commits affecting `/module/path`. Any commits which modify files in the module and outside will automatically be edited to omit the external changes.

# Cleaning History
After following the above steps, your repository should have an orphan branch containing only commits associated with your module. For these to make sense on their own, you may need to reword some of your commit messages, or otherwise rewrite history. How much of history you change is up to you, but now is an excellent time to clean up history if you are going to do so.

**If your original repository is private** or has ever contained private information, give the history on your new branch a once-over with `git log` and other tools to ensure that no private information has made it onto this branch.

## Rewording Commit Messages
To change commit messages rapidly, ensure that you are on `module_branch` and run `git rebase -i --root`, which will present a list of commit IDs and messages to you, one per line. You can do more powerful history editing from here by following the instructions presented in the text editor, but the directive to modify a commit message is `r`, or `reword`, which replaces `pick` in the to-do list.

## Changing File Structure and Names
You also may need to change the structure of the files in your branch to make sense for the repository you are contributing to. If you are contributing to the standard library, they may need to be under `lib/modules/`, or if you are contributing to a dedicated repository, they may need to be in the repository root.

To move files throughout history, you will need to rebase again. Use `git rebase -i --root` to open the rebasing to-do list, and replace the `pick` directive with `edit` for the first commit (the topmost), and any commit in which files are created or moved. Then, use `git mv` to change the path of any files from their original path to their destination one, and `git commit --amend` to include that change in the edited commit. Once amended, use `git rebase --continue` to proceed on to the next commit to change, or to finish.
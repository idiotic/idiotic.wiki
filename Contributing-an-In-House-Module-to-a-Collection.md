Oftentimes, one might write a module for in-house use, and polish it up over time until it becomes something useful for wider audiences. At this point, it may make sense for inclusion in a module collection, either in the standard distribution or in the [[Third Party Modules]] collection.

Extricating the module from your Git history may seem daunting, but may be desirable to showcase the process your module went through to get to the point it is at today.

# Separating your Module
In order to the history of your module's development into a collection's Git history, you will need to isolate its history into a seperate branch that we will call `module_branch`. How to do this depends on whether your module is a file or an entire directory.

## As a Directory
Splitting directories off from repositories is a common-enough task that the command `git subtree` was added in version `1.7.11`. You can use the command `git subtree split --prefix /module/path --branch module_branch` to create a new orphan branch `module_branch` that contains only commits affecting `/module/path`. Any commits which modify files in the module and outside will automatically be edited to omit the external changes.
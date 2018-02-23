## Branch Strategy

![](https://i.stack.imgur.com/ZVqYX.png)

# Types of branches

## Main branches

### 1. Master Branch

The master branch holds the application that is ready to be used by the users.
This branch is always present because it is made with the repository.

### 2. Development Branch

This branch has the source code for the application and does not have to be stable enough for release.
If the application in this branch is stable enough for release it will be merged into the master branch.

## Supporting branches

### 1. Feature branch

The feature branch is merged of the development branch and will be merged into the development branch if done.
This branch is used to create new features for the development branch and is normally not part of the origin repo.
If the feature is not relevant or a failure the branch kan be deleted without modifying the development branch.

### 2. Release branch

The release branch is used to implement small bugfixes and adjustments before release.
this branch is merged of the development branch and will be merged back into the development branch if ready.
this branch is useful because it makes it possible to work further on the development branch while features can be added for later releases.

### 3. Hotfix branch

The hotfix branch is used to fix severe bugs in the master branch.
this branch is merged from the master branch and can be merged back into the master branch but also into the development branch.
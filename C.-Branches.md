# Branching your git application.
___
## 1 What is a branch?
A branch is an alternative version of the work done within the git project. We create another version of the same code within the same project to prevent people from causing errors to each other. With this method, multiple people can work in the same code without errors occurring.
___
## 2 Making branches.
1. Within your folder open the Windows PowerShell.
2. Use the command: git branch cleanup 
3. use the command git branch delete_able
4. use the command git branch.

The commands in step 2 and 3 make the branches with the name cleanup and delete_able  
The syntax is 
___
git branch [name of branch]
___
You can try it a few more times if you are unsure of the workings. You now understand the basics of creating a branch
The command git branch shows you what branch you are currently working on and what branches are active in your project.
___
## 3 Delete and rename branches 
You can both delete and rename branches.
___
Delete command: git branch -d [name of branch]
Force delete command(deletes branch even when changed): git branch -D [name of branch]
Rename command: git branch -m [name of the branch] [name you want the branch to have]
___
Try it out with the commands:
git branch -m delete_able delete_able2
git branch -d delete_able2

Run git branch in between the commands to see the changes.

Warning: Deleting is permanent and should only be used with caution, normally try to rename the branch if you made a spelling error. Deleting get's prevented if changes are made to this branch unless you force delete
___
## 4 Checkout a branch.
The checkout command allows you to switch to another branch of git. 

[[https://i.imgur.com/izKeqD5.png]]
___
git checkout [branchname]
___
With this, you are allowed to switch to another work branch.
Do the following steps:
1. use the command: git checkout cleanup
2. in your code change the main text to: System.out.println("first commit step 2");
3. commit your changes as shown in your first commit https://github.com/Sijmen1/Workshopforbeginnergit/wiki
5. Close your java editor
4. use the command: git checkout master
5. open your main with your java editor.

As you can see, the branches now have varying code

## Branching from other branches
If you want to branch from another branch then the master branch just use the command branch checkout to get to another branch and then use the command git branch<branchname>
The branch command always copies the branch you are currently working on.
**make a branch called cleanup2 which is a copy of cleanup**
## The master branch.
The master branch is the most important of all branches, it is the branch that has the current version of your code that works. Generally it is not advisable to ever work on the master branch unless you are hotfixing or merging. 

With that we go on to our next chapter: https://github.com/Sijmen1/Workshopforbeginnergit/wiki/D.-Merging
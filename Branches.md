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
## 2 Delete and rename branches 
You can both delete and rename branches.
___
Delete command: git branch -d [name of branch]
Rename command: git branch -m [name of the branch] [name you want the branch to have]
___
Try it out with the commands:
git branch -m delete_able delete_able2
git branch -d delete_able2

Run git branch in between the commands to see the changes.

Warning: Deletable is permanent and should only be used with caution, try to rename the branch if you made a spelling error.
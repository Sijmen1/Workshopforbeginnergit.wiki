# Branching your git application.
___
## 1 What is a branch?
A branch is an alternative version of the work done within the git project. We create another version of the same code within the same project to prevent people from causing errors to each other. With this method, multiple people can work in the same code without errors occurring.
___
## 2 Making branches.
1. Within your folder open the windows powershell.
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

## 2 Delete branches 
You can delete a branch that you created by mistake with the command:
___
git branch -d [name of branch]
___
Try it out with the command: git branch -d delete_able
___
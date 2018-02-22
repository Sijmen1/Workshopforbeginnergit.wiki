#Branching and merging in more detail

This chapter will teach you how to commit, branch and merge in more detail.

##1 Committing while certain files are not ready

**Create a new branch with the name newcode and checkout set branch.
add a rule to java: System.out.println("moh git, moh problems");**

**Create a java class called garbage and fill it with useless data**
[[https://i.imgur.com/ZwwCIBq.png]]

Now you have to merge with the other class without commiting the garbage section. You can ofcourse always add it to the gitignore, but forgetting to note this to others can cause problems if the others try to commit it later.
Sometimes it is better to specify what you want to commit:

The method to achive this
be specific with staging:
Only stage the files you want to commit.
**in the shell use the command git stage (path to file ending with main.java)**

**in the shell use the command git **

**create a branch git branch newcode2**

**commit the rest of the files with the method learned before (because if you switch branches without saving these changes they are lost)**

**checkout the master git**

**use the command git merge newcode2**
If you check the code now you will see that the master has an empty garbage.java(it does create the java file in every class but it is empty), none of the broken code is taken with it. You can use this form of merging to prevent broken code from being sent out.

##2 removing files from the git repo when code needs to be merged when broken
**Checkout branch newcode**
**create a new branch called newcode3**
**Checkout newcode3**
**give the main the following line System.out.println("out of lame jokes");**
**Use the command: git ls-tree -r master --name-only**
**this returns the name of all your tracked objects**
___
git rm \<path to filename/mapname\>
* removes files from the git repository
___
**remove the garbage.java from the branch**
**Stage and commit all files**
**Checkout master branch**
**merge newcode3**
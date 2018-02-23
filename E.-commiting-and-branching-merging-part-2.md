#Branching and merging in more detail

This chapter will teach you how to commit, branch and merge in more detail.
**Create a new branch with the name newcode and checkout set branch.
add a rule to java: System.out.println("moh git, moh problems");**

**Create a java class called garbage and fill it with useless data**
[[https://i.imgur.com/ZwwCIBq.png]]
##2 removing files from the git repo when code needs to be merged when broken
**Checkout branch newcode**

**create a new branch called newcode2**

**Checkout newcode2**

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

**merge newcode2**

Now you have branch with the garbage.java and a master branch that still doesn't have one.

**Delete newcode 2 and newcode**

These functions are mostly useful when your master needs partial updates or when you need to remove old code from the git.

Next part: committing to github:
https://github.com/Sijmen1/Workshopforbeginnergit/wiki/F.-Sending-code-to-github.

## revert

If a commit is not relevant anymore or something went wrong there is a possibility to revert a commit to an older version.
this is don by the command git revert HEAD~1 -m [amount of commits in the past].
 
So if you want to revert to the previous commit you can do git revert HEAD~1 -m 1.
this wil create a new commit with the old application

# don't do this for now

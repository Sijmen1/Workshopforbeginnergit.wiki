# What is merging

In git you usually work with bigger teams on multiple branches, if you are done working on a branch and you have working code you start merging. Merging is the process of updating the master with newer codes from newer branches.
## 1 A clean merge.
The cleanup code is more pretty then the default code, therefore, you can merge git cleanup with the master.
___
git merge \<name of branch\>
* git merges(joins the code of the other branch with your current branch)
___
This command get's ran from the branch you want to merge with(usually the master branch). **checkout the master branch and use the command git merge cleanup**
After this the code from both branches should be the same again.

## 2 A conflicted merge
**Checkout the master branch and write into the main : System.out.println("I don't feel like doing this workshop but I have to because it is 5 percent of my grade");**

**Commit your changes**

**Checkout the cleanup branch and write into the main : System.out.println("I would be happier if I could sleep the day away");**

**Commit your changes**
You now got a damaged commit with merge errors, The commandline will give an error that looks somewhat like this:
[[https://i.imgur.com/GBKVLZ5.png]]
Which houses the following useful information.
[[https://i.imgur.com/3s1KlJ3.png]]

If you look at your main now your code should look like this:
[[https://i.imgur.com/O805XzX.png]]

which contains the following useful information:
[[https://i.imgur.com/B0zsIwG.png]]

You can fix this in 3 ways.
1. Use the code above the line of "=" and remove all the other garbage
2. Use the code below the line of "=" Use code below and remove all other garbage
3. Make a custom solution.

[[https://i.imgur.com/xi1l7dS.png]]
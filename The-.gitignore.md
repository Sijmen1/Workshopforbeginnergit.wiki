# The .gitignore
The gitignore is a very important document in git, it allows the person working to only include the code he wrote, this allows the makers of the code to share the code between different platforms that add different additional code.

In this chapter I am explaining how to make a basic gitignore, more functionality can be found here: https://www.atlassian.com/git/tutorials/gitignore

## 1 Making everything visible
Make sure all maps are visible in your mapping structure and make file extensions visible
[[https://i.imgur.com/cL8XOKw.png]]

## 1 Making the .gitignore
open the PowerShell again and write the following command: new-item .gitignore (this command is touch gitignore in Linux and Apple).

Open the file with notepad(or programs comparable to notepad).
If everything is going according to plan your map should be looking something like this(the names of the maps can vary):
[[https://i.imgur.com/bDtCX9c.png]]
Your gitignore contains the locations of maps and objects that you haven't programmed, in general that is everything but your src folder. The following lines can be made in gitignore:
___
\<mapname/filename\>/
* Everything in this map or file gets ignored in git.

\*.\<extensionname\>
* everything with this extension gets ignored in git(for example git ignore *.txt makes git not track all txt files)

\/*

/*/

* everything within the folder gets ignored with these 2 lines.

!<mapname/filename>/

* everything within this folder/file doesn't get ignored
___

Add every map except the git map and the src to the .gitignore. Also make sure that all iml files get added to the gitignore. The final gitignore should look something like this:

[[https://i.imgur.com/dX6b13L.png]]
_it is still really simple, but depending on what you want to share this gitignore can be really complicated._

# 2 Fixing a fex gitignore mistakes.
Usually you add the .gitignore before you make a git structure, this prevents git from doing unnecessary work and makes sure that you don't sent all kinds of useless data that others can't use in their software. The reason we didn't add it directly is that it will happen that people make this mistake with git. So where you can skip this step if you directly add the gitignore we will now teach you how to fix your project if you do this too late.


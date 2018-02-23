# The basics
Some sources:
https://www.atlassian.com/git/tutorials/gitignore gitignore information.
___
## Step1 Check if you have git installed.
Make sure you have installed git by opening the command line and using the command git --version . If git isn't installed yet,try installing it over here: https://git-scm.com/downloads.
___
## Step2 Create the mapping needed and initialize your git project
<img src="https://i.imgur.com/7rdfpS8.png | width=20" alt="Image didn't load" width="150" height="180">

1. Create a new empty map 
2. Make a basic java project with the program you prefer within the folder(eclipse or intellij, try to only make a main)

2. Open the folder with the new project in it.

3. Open the command line in that folder(Shift right click in windows+ open windows powershell)
4. In the command line type the following command : Git init .
5. If you get a warning that there is no user set, use the following commands:
    1. git config --global user.email [Email adrees placed within: ""]
    2. git config --global user.name [Name placed within ""]
    3. try git.init again


[[https://i.imgur.com/8uTziTy.png]]
___

## 2 the .gitignore
The gitignore is a very important document in git, it allows the person working to only include the code he wrote, this allows the makers of the code to share the code between different platforms that add different additional code. For example if you look at the actions of step 1, making the project in eclipse looks like this:
[[https://i.imgur.com/SCbIpd6.png]]
While in intellij it looks like this
[[https://i.imgur.com/0kFeR04.png]]

### 1 Making everything visible
Make sure all maps are visible in your mapping structure and make file extensions visible
[[https://i.imgur.com/cL8XOKw.png]]

To make the code compatible you make sure you don't share non man made code with github.

### 1 Making the .gitignore
open the PowerShell again and write the following command: new-item .gitignore (this command is 'touch .gitignore' in Linux and Apple).

Open the file with notepad(or programs comparable to notepad).
If everything is going according to plan your map should be looking something like this(the names of the maps can vary):
[[https://i.imgur.com/bDtCX9c.png]]
Your gitignore contains the locations of maps and objects that you haven't programmed, in general that is everything but your src folder. The following commands can be made in gitignore:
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

**Add every map and file except the git map and the src to the .gitignore. Also make sure that all iml files get added to the gitignore as these change from name if you update the project. if you are on intellij**
The final gitignore should look something like this:

[[https://i.imgur.com/dX6b13L.png]]
_it is still really simple in the examples, but depending on what you want to share this gitignore can be really complicated as more files and maps that you don't want to share get added._

Next step, first commit: https://github.com/Sijmen1/Workshopforbeginnergit/wiki/B.-Git-commit-v1
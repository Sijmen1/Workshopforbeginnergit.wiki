# The basics
___
## Step1 Check if you have git installed.
Make sure you have installed git by opening the command line and using the command git --version . If git isn't installed yet,try installing it over here: https://git-scm.com/downloads.
___
## Step2 Create the mapping needed and initialize your git project
<img src="https://i.imgur.com/7rdfpS8.png | width=20" alt="Image didn't load" width="150" height="180"><br>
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
## 3 Your first commit.
1. Add the following line to your main: System.out.println("first commit");
2. Use the following command git stage [path to src folder]. This places the source folder(which the main is in) ready to commit.
3. Use the program git commit. This will open a vim editor.
    1. The following commands are useful in the vim editor:
    2. Press s to start writing in this command line
    3. Press ctrl+c once you are done writing your message.
    4. After pressing ctrl+c press :wq to save the file and close it.
4. on top of the message write a commit message, this can be anything you want, except empty. Do not use hashtags since they make your message a comment.
5. Save and close the file
<br> [[https://i.imgur.com/3BLmd7D.png]]<be>
_example of a commit_

You have now commited your first file.

Next up: branching and checkouts.
https://github.com/Sijmen1/Workshopforbeginnergit/wiki/Branches

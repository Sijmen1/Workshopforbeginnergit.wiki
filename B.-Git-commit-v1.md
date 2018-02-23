Commits are saves of your current code, they keep the previous versions of code saved so you don't lose it. if I were to visualize it it would look like this.
## 3 Your first commit.
Git stage: putting which items you want to commit.
**Follow the following steps**

1. Add the following line to your code main: System.out.println("first commit");
2. Stage your commit with git stage -A
1. If you want want to see whats in the git stage use the command: git diff --cached
3. Use the command: git commit. This will open a vim editor.
    1. The following commands are useful in the vim editor:
    2. Press s to start writing in this command line
    3. Press ctrl+c once you are done writing your message.
    4. After pressing ctrl+c use the command :wq to save the file and close it.
4. on top of the message write a commit message, this can be anything you want, except empty. Do not use hashtags since they make your message a comment.
5. Save and close the file
6. Alternatively you can write git commit -m "message here"  (this has way less editing options)
<br> [[https://i.imgur.com/3BLmd7D.png]]<br>
_example of a commit_

You have now commited your first file.

___
git stage\<filename/foldername\>
* It sometimes is more useful to commit one single file you then use this command.
___

Next up: branching and checkouts.
https://github.com/Sijmen1/Workshopforbeginnergit/wiki/C.-Branches

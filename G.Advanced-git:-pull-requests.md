# Extra credits lesson
An interactive tutorial if you want to do more: https://www.atlassian.com/git/tutorials/making-a-pull-request
___

## 1 What is a pull request, and why do people use it?
Sometimes when working on a complex, or open source project that isn't fully in your control. You'll want to commit changes to the master, but you don't have the rights to just merge your branch without having it be checked out first. This is where pull requests come in. They're a nice and convenient way for you to have your code checked by others before a merge happens on the master branch. It's also possible for you or others to add commits to the pull request, this is usefull for instance when your proposed fix makes another part of the application not work properly, or if your implementation of a new features has some bugs that people want to solve before merging.

___

## Step 1: fork the repository
The first step in making a pull request is using a repository someone else has already made, you can use this one as an example. You should still have a repository locally you can use to make a pull request. The first thing you need to do is make a place for your code to sit publicly so the pull request can reference that place. Forking this repository is the easiest way to do that (make sure you have a github account)

1. Press the fork button in github
[[https://i.imgur.com/8U81Dc9.png]]
2. You should see this screen as github creates a repository for you
[[https://i.imgur.com/RmEGvqa.png]]

___

## Step 2: add a remote to your local repository
Adding a remote to your local repository is simple, now that you forked this repository there should be one in your account on github. 

1. Click on your account icon in the top right of github
[[https://i.imgur.com/VsF9yhX.png]]
2. Click on your profile
[[https://i.imgur.com/Qb5dJMU.png]]
3. Click on repositories and find the Workshopforbeginnergit one
[[https://i.imgur.com/NWzSeN2.png]]
4. Add the **source** remote repository (https://github.com/Sijmen1/Workshopforbeginnergit.git) as a remote in your local git repository by typing git remote add [name for repository] [repository url] (the name doesn't have to correspond to the remote name of the repo, but for this example it's easier)
5. You can see your remote repository by typing git remote -v
[[https://i.imgur.com/r965Kpp.png]]
6. Pull the **source** repository (https://github.com/Sijmen1/Workshopforbeginnergit.git) in a new repository

___

## Step 3 create a pull request

After creating your repository and merging, it's finally time to write your first pull request. The pull request syntax is as follows: git request-pull [-p] [start] [url] [end], this looks very intimidating, but it's not so bad. 
- The -p means you want to add patch text to your output, because you probably didn't create any patches, you can ignore this for now.
- The start parameter is the place in the source repository you want your pull request to fit in, say you edited the v1.0 of an application, but the master is already at v1.2, you want to specifiy you made a patch for version v1.0. This is not something that we're going to use in our example right now, but in practice this is a very useful tool. The argument accepts the SHA hash of the commits, these can be found on the commits tab in the repository.
[[https://i.imgur.com/zfb0skz.png]]
[[https://i.imgur.com/1MPuqJu.png]]
- The url parameter is the repository you want to create the pull request **from**, this has to be repository that's visible to the people you send the pull request to. For now you don't have to worry about visibility, github defaults to having all your files be open to the public.
- The end parameter is the commit in your local repository to select for the pull request. Say you've edited some more stuff, but aren't ready to create a patch with all the code yet, you can select a previous version of your code to create the pull request. For now we'll stick to the default by ommiting it (which is HEAD, or in laymans terms the last commit done to the repository)

Your output should look like this

[[https://i.imgur.com/yCLLYW5.png]]

___

## Step 4. Actually doing a pull request

You've probably noticed by now, that even though your pull request syntax was correct (maybe after a few tries) nothing shows up in the pull request tab on github. This is because git doesn't support actually posting pull requests to servers as github, instead it creates a message that is readable by humans that contains the commits that differ between you and the source server, so you can send this to the repository owner via something like email. Of course, this is not how we do things today, as that'd be cumbersome, but this is a good thing to know about.

Actually creating a pull request is pretty simple;

1. Go to the repository you want to create a pull request for.
2. Select the pull requests tab
3. Click the new pull request button
[[https://i.imgur.com/B6VA2lA.png]]
4. Click compare across forks and select your forked repository
[[https://i.imgur.com/1vZMB3C.png]]
5. Now click create pull request and *presto* you can make your first pull request, note that this process will be different depending on the git platform you choose, but they will all be quite similar. You can also use some advanced settings in github, such as setting reviewers, milestones and other things.
[[https://i.imgur.com/0TLLMAN.png]]
6. Once you click on create pull request again, you'll be shown a screen with your pull request, and any conflicts it might cause in the main project.
[[https://i.imgur.com/aBuH0ti.png]]
https://github.com/Sijmen1/Workshopforbeginnergit/wiki/H.-Branch-strategy


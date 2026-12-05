# Introduction To Git

## Introduciton 

Git is like a really epic save button for the files and directories (offically, it is a "version control system").

A Short History of Git :

As with many great things in life, Git began with a bit of creative destruction and fiery controversy.

The Linux kernel is an open source software project of fairly large scope. During the early years of the Linux kernel maintenance (1991–2002), changes to the software were passed around as patches and archived files. In 2002, the Linux kernel project began using a proprietary DVCS called BitKeeper.

In 2005, the relationship between the community that developed the Linux kernel and the commercial company that developed BitKeeper broke down, and the tool’s free-of-charge status was revoked. This prompted the Linux development community (and in particular Linus Torvalds, the creator of Linux) to develop their own tool based on some of the lessons they learned while using BitKeeper. Some of the goals of the new system were as follows:

Speed

Simple design

Strong support for non-linear development (thousands of parallel branches)

Fully distributed

Able to handle large projects like the Linux kernel efficiently (speed and data size)

Linus Torvalds the creator of linux build Git in 2005. 

The Three States
Pay attention now — here is the main thing to remember about Git if you want the rest of your learning process to go smoothly. Git has three main states that your files can reside in: modified, staged, and committed:

Modified means that you have changed the file but have not committed it to your database yet.

Staged means that you have marked a modified file in its current version to go into your next commit snapshot.

Committed means that the data is safely stored in your local database.

This leads us to the three main sections of a Git project: the working tree, the staging area, and the Git directory.

## Version Control 

A save in a text editor records all of the words in a document as a single file. You are only ever given one record of the file, such as essay.doc, unless you make duplicate copies like essay-draft1.doc, essay-draft2.doc and essay-final.doc (which is difficult to remember to do and keep track of).

However, a “save” (known as a “commit”) in Git records a snapshot of the files and folders at that point in time. At the same time, Git keeps a historical record of each snapshot. This feature is a game changer. As an individual developer, Git enables you to review how your project grows and to easily look at or restore file states from the past. Once connected to a network, Git allows you to push your project to a remote storage facility such as GitHub (or other alternatives such as Bitbucket, Beanstalk or GitLab), like “saving to the cloud”. This of course helps for sharing and collaborating with other developers.


About Version Control
What is “version control”, and why should you care? Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later. For the examples in this book, you will use software source code as the files being version controlled, though in reality you can do this with nearly any type of file on a computer.

If you are a graphic or web designer and want to keep every version of an image or layout (which you would most certainly want to), a Version Control System (VCS) is a very wise thing to use. It allows you to revert selected files back to a previous state, revert the entire project back to a previous state, compare changes over time, see who last modified something that might be causing a problem, who introduced an issue and when, and more. Using a VCS also generally means that if you screw things up or lose files, you can easily recover. In addition, you get all this for very little overhead.


### Popular VCS tool know as - RCS

- Long ago programmer build local vcss that had a simple database that kept all the channges to files under version control.
- Keep patch sets (differnces between files) in a special format on disk.

### Centralized Version Control Systems - CVCS

- Build for collaborate with other developers on other systems. 
- They have single server that contains all the versioned files and number of client that checck out files from that central place. 
- Risk : Centeral level server failure loss all of it.

### Distributed Version Control Systems - DVCS

- Git, Mercurial, Darcs. 
- Full mirror the repository, including it's full history. 
- If any server dies and these systems were collabrating via that server, any of the client repositories can be copied back up to the server to restore it. 


## Git vs GitHub

While Git works on your local machine, GitHub is a remote storage facility on the web for all your coding projects. This means that by learning Git, you will get to showcase your portfolio on GitHub! This is really important because almost all software development companies consider using a version control system like Git to be an essential skill for modern web developers. Having a GitHub portfolio will provide proof to future potential employers as to what you are capable of.

Git and GitHub work together. The general idea is that you do your work on your local machine using Git to manage your “saves”, then store things remotely by “pushing” to GitHub. If needs be, you can “pull” from GitHub to download and sync your local machine with the remote. This is extra valuable for collaborative work, allowing everyone to stay in sync with changes coming from all over the place. People can also review work on GitHub and manage how changes from different places come together.


### Git SETUP :
- Your Indentity :
  git config --global user.name "John Doe"
  git config --global user.email johndoe@example.com

  git config --list --show-origin

- Default Branch Name : 
  git config --global init.defaultBranch main

- Check Indentity : 
  git config user.name -- Name of user
  git config user.email -- User email

- Clone Remote Repo :
  Copy the SSH URL from the GitHub. 

- Command : 
  git clone git@github.com:USER-NAME/REPOSITORY-NAME.git

- Check the Repo : 
  git remote -v

- Connect Repo : 
  git add origin repo-link

- Chnage Origin :
  git set-url origin repo-link

- Files Staging, Commits, Push Commands : 
  touch hello_world.txt
  git status 
  git add . or git add hello_world.txt
  git commit -m "Add hello world file"
  git log
  git push origin main and after wards git push only works.

The basic Git syntax is program | action | destination.

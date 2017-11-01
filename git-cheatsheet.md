
# Git commands

## git clone https:xxxxxxxxxx
Clone a repository into a new directory (from the address of the remote server) 

## git remote add origin https:xxxx
match a remote URL xxxx with a name, and your default remote is usually called origin

## git init
After you create a folder for your project, go into that folder, and
git init creates an empty Git repository (a .git directory) or reinitialize an existing one.

## git config --global user.name “XXX”
Setting your Git username for every repository on your computer.
For a single repository, remove --global.

## git config --global user.email “xxx@xxxx.com”
Config git email

## git config --list
List all git configuration 

## git status
Show the working tree status
 
## git add filename
Add the files in your local repository. This stages them for the commit.

## git add .
Add all new and modified files.

## git commit -m “put comments here”
Commit the files that you've staged in your local repository.
Without -m "xxx" => use default editor

## git log
Show commit logs

## git log -p
Shows all changes in each commit

## git log -- filename
See log of filename

## git diff filename
To see the difference between files in working tree and staging area.

## git diff --staged filename
To see the difference between files in staging and history area (the most recent commit)

## git rm filename
Remove a file from **working tree** and **staging area**.
(git rm -r folder)

## git rm --cached filename
Remove file from **staging area**, and then if you
**git commit -m 'comments'** the file will be removed from **repository** also.
The file will not be deleted in the working tree.
(git rm -r --cached folder)

## git checkout -- filename
Undo change of file in the working tree (file from staging to working tree)

## git checkout yyyy -- filename 
Restore from an earlier commit (hash:yyyy) back to **working tree** and **staging area**.

## git reset HEAD filename
undo change of file in the staging area
Restore file from latest (using HEAD) commit to the staging area

## git branch
List, create or delete branches

## git fetch --all --prune
Download objects and refs from another repository
--all: Fetch all remotes
--prune: Before fetching, remove any remote-tracking references that no longer exist on the remote.

## git pull ##
Fetch from and integrate with another repository or a local branch
(git pull = git fetch + git merge FETCH_HEAD)

## git rebase ##
Reapply commits on top of another base tip

.gitignore
files you don't need to track

# Reference
## pro git book by Scott Chacon: 
https://git-scm.com./book/en/v2 
## visual git reference by Mark Lodato: 
http://marklodato.github.io/visual-git-guide/index-en.html  
## git cheatsheet - An interaction from NDP software: 
https://ndpsoftware.com/git-cheatsheet.html#loc=workspace; 
## Git远程操作详解
![](http://image.beekka.com/blog/2014/bg2014061202.jpg)
http://www.ruanyifeng.com/blog/2014/06/git_remote.html
## Visualizing Git Concepts with D3
http://marklodato.github.io/visual-git-guide/index-en.html

## Workingflow

Grace:

**git checkout master**
make sure I am on master branch

**git fetch --all --prune**
make sure my origin sync with the remote origin

**git pull**

**git branch xxx**
Create a branch if I need to.

**git checkout xxx**
Switch to that branch and modify the code ...

**git rebase master**
If I modified the code on my branch, after I fetch and pull the latest code,
git rebase put my revision on the top of the latest code. 

**compile and ...**
compile the code and make sure that everything looks right

**git push -f** 

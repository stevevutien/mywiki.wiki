##Simple Git commands
####1.clone
`git clone your repository url .git`

####2.Create branch

`git branch <name of branch>`  

or

`git checkout -b <new-branch> <existing-branch>`  

####3. ****  


####4.Switch to your branch

`git checkout hung`  

*/check out meaning : switch/  


####5.Add folder to git 

`git add app/design/frontend/apres/`

####6.Add file to tracking

`git add file.phtml`

####7.Git commit :

`git commit -m "add file"`

####8.push to remote

`git push origin <branch name>`  

``git push origin hung`  

`git checkout master`

####9.git merge <branch name>

10.


## Stash 

`
git stash list [<options>]
git stash show [<stash>]
git stash drop [-q|--quiet] [<stash>]
git stash ( pop | apply ) [--index] [-q|--quiet] [<stash>]
git stash branch <branchname> [<stash>]
git stash [save [-p|--patch] [-k|--[no-]keep-index] [-q|--quiet]
	     [-u|--include-untracked] [-a|--all] [<message>]]
git stash clear
git stash create [<message>]
git stash store [-m|--message <message>] [-q|--quiet] <commit>
`

***

setup new account 
steve-vus-MacBook-Pro:apres stevevu$ git config --global user.name "Hung"
steve-vus-MacBook-Pro:apres stevevu$ git config --global user.email "hung@junowebdesign.com"
steve-vus-MacBook-Pro:apres stevevu$ git config -l

***
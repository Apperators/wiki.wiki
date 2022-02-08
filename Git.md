## Git Flow
There aren't any hard and fast rules other than make sure to pull before you push and resolve any merge conflicts. And NEVER push code with failing tests or no tests. If you need to push failing code or tests so that someone else can pull it and work on a solution, it is preferred that you push to a branch. We also encourage using pull rebase instead of pulling and resolving merge conflicts.

*If anything is developed outside of the pairing context then it must be thoroughly peer reviewed before being pushed. 

**Pull Rebase Example**
1. let's say you have local changes that you need to push to the repository's master branch
2. `git pair <your initials> <your pair's initials>` if your computer is configured to handle git pairing. If not then include at the beginning of the commit message. 
3. stage your changes with `git add .` (As there are other ways to stage files, the method is really up to preference. However, we do recommend scanning through each of the changed files to ensure that nothing is accidentally pushed such as a console.log or experimental code.)
4. commit your changes with `git commit -m '#<issue number> <message here>'`
5. pull rebase any changes you don't have locally with `git pull -r`
6. if there are merge conflicts follow this flow, otherwise skip this step: resolve conflicts, run unit tests and check that it is compiling, stage the resolved files, and continue the pull rebase with `git rebase --continue`
7. push the changes to the repo with `git push`

## Helpful Commands

### Repository Setup and Branches
`git init` --> turns a directory into a git repo locally    **You Probably Won't Need This**                 
`git clone <repo url>` --> creates local git repo and clones the code from the online repo into it                             
`git checkout -b <branch>` --> creates new branch and switches to that branch           
`git checkout <branch>` --> switch to a particular branch                
`git branch -a` --> list all branches  

### Pushing and Pulling           
`git status` --> shows added or un-added files, also how many commits you're behind or ahead of the master.  
`git pair <initials> <initials>` Track who you has contributed to the code you are about to commit and who you're committing with. There can be more than two pairs of initials if applicable. The initials are set in the .pairs file.  
`git add .` --> add/stage all files for commit  
`git add <file name>` --> add/stage specific file for commit               
`git commit -m "<commit message>"` --> commit with a message before push. **Make sure the commit message is descriptive and HELPFUL. Tie it to a story number if applicable by using #<story number> at the beginning of the message.**  
`git pull --rebase` or `git pull -r` --> after committing you can do a pull rebase which will either auto-merge or reveal conflicts for you to resolve BEFORE pushing.
`git rebase --continue` --> if you rebase and get merge conflicts, then after resolving and staging the conflicts you'll need to run this command before pushing.  
`git rebase --abort` --> if you need to cancel a rebase use this  
`git push` --> push committed changes to origin master or whichever tracking branch your upstream is set to use  
`git remote add origin <url>` --> if you created the repo locally versus cloning  
`git push -u origin master` --> if you created the repo locally versus cloning  

### Stashing
`git stash list` --> list all stashed entries  
`git stash` --> stash changes without a message  
`git stash pop` --> remove and apply last stashed entry  
`git stash apply` --> apply last stash entry without removing from stash  
`git stash push -m "<stash message>"` --> stash changes with a message  
`git stash pop stash@{n}` --> remove particular entry from stash list  

### Remove Branches
`git branch | grep -v "master" | xargs git branch -D` --> removes all local branches except for master        
`git branch -d <branch name>` --> remove specific local branch

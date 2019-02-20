# GIT main console commands:
At first we **must** do two command -  
  
*Add username in GIT configuration:*  
`git config --global user.name "YOUR_USERNAME"`   
 
*Add username in GIT configuration*   
`git config --global user.email "YOUR_EMAIL"`   
     
**After:**
  
*Clone remote repository:*      
`git clone <link>` 
  
*scanning directory for existance .git file:*  
`git init`  
  
*status of directory (tracked / untracked / modified files)*  
`git status`  
  
*add ALL files in prepared repository*  
`git add .`  
  
*add <File name> files in prepared repository*  
`git add <File name>`  
  
*add comment for LAST change in repository*  
`git commit -m "YOUR_COMMENT"`  
  
*add 1st commit / other commits*  
`git push origin master / git push`  
  
*commit without "add ."*  
`git commit -a -m "YOUR_COMMENT"`  
  
*create new branch*  
`git branch <NEW_BRANCH_NAME>`  
  
*show list of all branches*  
`git branch`  
  
*delete <BRANCH_NAME>*  
`git branch -d <BRANCH_NAME>`  
  
*change branch for working*  
`git checkout <NEW_BRANCH_NAME>`  
  
*list of all commits in project*  
`git log --graph --all --decorate`  
  
*merge current branch with BRANCH_NAME*  
`git merge <BRANCH_NAME>`  
  
*Exit VIM (if you don't know what is it - ask me)*  
`:wq`  
  
*cancel merge*  
`git merge --abort`  
  
# Delete LAST commit:

`git reset —hard HEAD~1`  
`git push —force`
  
# Algorytm for push:  
 
`git status`  
`git add .`  
`git commit -m "MESSAGE"`  
`git push`  
  





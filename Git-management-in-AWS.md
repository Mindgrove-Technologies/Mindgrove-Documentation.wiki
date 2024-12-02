## GIT AWS
### To create a repo
```bash
cd /eda/mindgrove/project/repo
mkdir {REPO_NAME}
cd {REPO_NAME}
git init --bare
```
The above commands will create the repo which can be cloned anywhere you want. When a new repo is cloned, initially it will not have any branch. So it needs to be cloned at one place, do a "Initial Commit", let's say adding a README.md and the push it using the below command:
```bash
git push origin master
```
Then the repo can be used as usual.

### To clone the repo at your desired location
```bash
cd {TO_PLACE_WHERE_TO_CLONE}
git clone /eda/mindgrove/project/repo/{REPO_NAME}
cd {REPO_NAME}
```
Whenever a new clone is done, please change the user namd and email in that repo so that all the commits done will be associated with your name rather than the global user name.
```bash
git config --local user.name "{NAME}"
git config --local user.email "{MAIL_ID}"
```

### General git commands to use
- The below comand shows the status of the repo. It gives information about which branch you are in, which files have been modified, which files are untracked. 
```bash
git status
```
- Use the below commands to add and commit the modified or new files.
```bash
git add {FILES}
git commit -m "{COMMIT_MESSAGE}"
git push
```
- Use the below command to create a branch. Branches are a copy of the source branch on which further development can be made without affecting the source branch.
``` bash
git checkout {SOURCE_BRANCH}
git checkout -b {NEW_BRANCH_NAME}
```
- NOTE: When a push is need to be done from a new branch the first time, use the below command to push the new branch
```bash
git push origin {NEW_BRANCH_NAME}
```

#### TAG IT 
- When you are satisfied with the current state of the repo or potentially getting ready for a drop. Tag it so we can trace it.
```bash
git tag -a <TAG NAME> -m <Message about the TAG in double quotes>
```
"-a" means the tag is annotated

Command Usage
```bash
git tag -a v1.4 -m "my version 1.4"
```



### Branch management
Every repository will have a **master** branch which should contain final working project of the scripts. Only once the whole sec-IoT_Prod is done, it gets merged into the **master** branch.

Every repository will contain a **development** branch where all the development commits will be done. 

For each task, a branch need to be created which at most cases will be updated by only a single person, but it can be done by multiple persons also if demanded. Once it is assumed that the branch is somewhat stable, it can be merged to **development** which then can be used by others.

All the merges need to be done after a simple review of the code, where the reviewer will check the syntax, any coding logic etc.

## Report an issue
Please use this link to log an issue with the setup process
 
https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/issues

- When permission denied errors arise, please follow the procedure mentioned in the below issue link: https://github.com/Mindgrove-Technologies/Mindgrove-Documentation/issues/1

## Visit the discussions 
Check if the issue you are currently facing has been solved previously by visiting the discussions page.

If you need any help with setting up, Use discussions to start a thread properly explaining installed tool, installation process and if applicable errors/warning and if applicable any help required. 


https://github.com/Mindgrove-Technologies/Utilities/discussions?discussions_q= 
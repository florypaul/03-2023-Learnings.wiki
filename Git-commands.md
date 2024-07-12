### Git commands - try using Git Cli https://git-scm.com/book/en/v2/Getting-Started-The-Command-Line

#### Create a new branch
git checkout -b "enter branch-name"
***

### Git pull and merge from a different branch
git pull origin different-branch-name

### to omit verify
git push --no-verify

### Lint fix
npm run lint -- --fix


#### If you want create a new branch to retain commits you created, you may do so by using -c

git switch -c <new branch name>

***

#### to undo the above operation
git switch-
***


#### set up SSh key
https://support.atlassian.com/bitbucket-cloud/docs/configure-ssh-and-two-step-verification/

***

#### To reset commit - Undo commit
git reset --hard <commit number>

***
####  Git merge from master branch
1. git checkout master branch - git checkout <master-branch-name>
2. git pull (from master branch)
3. git checkout your branch - git checkout <your-branch-name>
4. git merge with master branch - git merge <master-branch-name>

#### Git push
1. first run git lint-all
2. git run test-all
3. git add . or git add filenames
4. git commit -m "commit message"
5. git push





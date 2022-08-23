1. Create new branch in Azure DevOps repository (ex. testBranch_(your name))
2. Create new branch in local repository with the same name

Commands:

`git branch testBranch_(yourName)`

`git checkout testBranch_(yourName)`

`git branch --set-upstream-to=origin/testBranch_(yourName) testBranch_(yourName)`

3. Do some changes in the files ex. add notepad file or something
4. Track all the files - `git add`. 

 `git commit -a -m "message here"`

 `git push origin`

5. Now you can pull request from testBranch_(yourName) in Azure DevOps to Dev branch.







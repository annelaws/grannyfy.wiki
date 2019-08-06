# Starting a new feature

When you want to start a new feature. You have to create a new branch to work from:

`(master) git status (CLEAN)`

`(master) git checkout -b my-feature`

***

# Finishing a feature

You've just finished you feature. Now it's time to make a last commit, create a pull request and go back to master branch:

`(my-feature) git add .`

`(my-feature) git commit -m 'XXXX'`

`(my-feature) git push origin my-feature`

`(my-feature) git status (CLEAN)`

`(my-feature) hub browse`

`[GO CREATE A PULL REQUEST ON GITHUB]`

`(my-feature) git checkout master`

`(master)     git pull origin master`

`(master)     git sweep`

`(master)     git checkout -b my-new-feature`

***

# Getting latest changes from master

When you want to get the latest changes from master on my branch:

`(my-feature) git add .`

`(my-feature) git commit -m 'XXXX'`

`(my-feature) git status (CLEAN)`

`(my-feature) git checkout master`

`(master)     git pull origin master`

`(master)     git checkout my-feature`
`(my-feature) git merge master`

# Conflicts solving

When you can't merge a PR due to conflicts in an unmergeable_branch, follow this process:

`# first make sure your git status is clean on your current branch`

`git status` # if not clean, add and commit your work`

`# go to your local master branch`

`git checkout master`

`# update your master branch locally with github's master`

`git pull origin master`

`# go back to unmergeable_branch`

`git checkout unmergeable_branch`

`# merger master in unmergeable branch to solve conflicts locally`

`git merge master`

`# now you've fetched all conflicts locally, time to solve them`

`# open sublime and solve conflicts (locate them with cmd + shift + f <<<<<<<)`

`# commit your code`

`git add .`

`git commit -m "conflict solving"`

`git push origin unmergeable_branch`

`# open your PR on github to merge it`

`hub browse`

`# merge your PR on github`

`# go back to your terminal and update your local master with merged files`

`git checkout master`

`git pull origin master`

`# create a new branch for next feature`

`git checkout -b next_feature`

***


# Fix an accidental commit to master

When you committed some changes to master and wanted to commit them to a new branch, follow this process:

`# create a new branch from the current state of master`

`git checkout -b some-new-branch-name`

`# remove the commit from the master branch`

`git checkout master`

`git reset HEAD~ --hard`

`# go back to your new branch`

`git checkout some-new-branch-name`

`# your commit lives in this branch now`

`# if you want to make sure it does...`

`git push origin some-new-branch-name`

`# ...go check it out by yourself`

`hub browse`
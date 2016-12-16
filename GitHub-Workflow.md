## Overview: Starting, Implementing, and Merging Changes to the Code Base
* When changes are needed (e.g., a new feature, a bug fix), a new branch should be created to deal with it appropriately
   * Under normal circumstances, the master branch should _never_ be committed to directly!
* A branch can be created on the GitHub (i.e., origin) repository and cloned locally onto your machine
* Changes are reflected on the repository by adding and committing files
* Changes are reflected on the origin repository when commits are _pushed_ from a local machine to the origin repository
* When changes of a branch are finished and there are no merge conflicts, a pull request from the branch to master is submitted
* After a sufficient number of people code review the pull request and any additional changes are accounted for, the pull request can be safely approved

## Cloning the GitHub Repository
```
git clone https://github.com/andrewtran1995/gold-project.git
```

## Creating and Cloning a New Branch
* Create a new branch using the following naming convention by using the GitHub repository web-page of the project:
   * _feature/branch_name_
   * _chore/branch_name_
   * _bugfix/branch_name_
* Clone the repository on your local machine with the following steps
```
// assuming you have already cloned the directory
git fetch // fetches and updates list of branches
git checkout nameOfBranch // for branch feature/my_feature, nameOfBranch == feature/my_feature ... there is no need to prepend "origin/"!
```
* StackOverflow: [How to check out a remote Git branch?](http://stackoverflow.com/questions/1783405/how-to-check-out-a-remote-git-branch)

## Committing and Pushing Changes
* Changes you make to the local copy of your branch should be **committed** on a regular basis, so other people viewing your code can see how it changed over time
* To commit files, do a "git add" to add files to a commit before committing
```
git add my_changed_file
git commit -m "Commit message explaining your changes"
```
* When you want to push your commits to the origin repository on GitHub, do a "git pull" to resolve any merge conflicts, verify that the branch you are pushing to is the right one, and then push
```
git pull
git branch -vv // verify that the tracking branch of your local branch has the same name as your local branch
git push
```

## Merging Into the Master Branch
* When you are ready to merge the changes of your current branch to the Master branch, create a Pull Request using the GitHub web-page
   * Make sure there are no merge conflicts when you submit the pull request! You can check for any merge conflicts by attempting to pull from the master branch:
```
git pull origin master
```
* Have at least one person (ideally two) to code review your code
* Some items that code reviews should keep in mind are the following:
   * Readability: is it easy to follow the logic of what is done?
   * Maintainability: are the implemented changes easy to change if need be, or are they implemented in a confusing and brittle fashion?
   * Consistency: do the changes follow the conventions of the rest of the code-base to provide a consistent, coherent solution?
* When the code is approved, especially if requested changes are implemented, then the pull request can be safely approved and the previous branch can be deleted
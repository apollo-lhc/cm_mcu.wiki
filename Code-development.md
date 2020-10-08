The code for the MCU must be developed on a branch that is not the master branch. The master branch is protected -- you can only submit pull requests to the master branch, not push directly to master. 

The pull requests undergo a continuous integration build as described in the top level README file and then the PR must be reviewed by someone before being merged. 

Best practice is to rebase the branch to the master before submitting a pull request.
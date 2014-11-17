# References

Workflow and project organization

* Blog post [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)
* Tutorial [Git Workflows](https://www.atlassian.com/git/workflows)

Git scripts and tools
* [Git submodule helper scripts & gui](https://github.com/kollerma/git-submodule-tools)

# Git on the web

* [creating folders on github.com without using git](http://stackoverflow.com/a/18791455): typing the path with slashes like "/".

# Basic git commands

References

* [http://git.or.cz/course/svn.html](http://git.or.cz/course/svn.html)

Configuration

    git clone https://github.com/username/Hello-World.git # local repository will be named *origin*.

> In clone's default setup, the default local branch tracks the origin remote, 
> which represents the default branch in the remote repository.

update via [stackoveflow.com](http://stackoverflow.com/questions/1309878/a-git-pull-command-works-like-svn-update#comment1145653_1309878)

```
# svn update
git pull
```

> An equivalent of "svn update" would be "git pull --rebase". 
> Also please remember that you can do "git fetch" separately from the "git merge" part of "git pull".
 
Commit

```
git add README
git commit -m 'first commit'
git push origin master
```

# Clone a single repo

```
git clone -b gh-pages --single-branch https://github.com/variani/thesis.git thesis-gh-pages
```

# Clone a github repo

```
# fork the repo on github.com

# clone
git clone https://github.com/variani/lme4.git

# configure the local repo to keep track on the original repo
git remote add upstream https://github.com/lme4/lme4.git
git fetch upstream
git branch -a

# change code to `upstream/flexLambda`
git checkout upstream/flexLambda

# create a local branch with the same name `origin/flexLambda`
# - this new branch will be syncronized with `upstream/flexLambda`
git checkout -b flexLambda upstream/flexLambda

# create another local branch `origin/flexLambda-dev` with a starting point `origin/flexLambda`
git checkout -b flexLambda-dev flexLambda

# add and push changes
touch R/flexLambda.R
git add R/flexLambda.R
git commit -m 'first change'
git push origin flexLambda-dev

# pull 
git pull origin flexLambda-dev
```
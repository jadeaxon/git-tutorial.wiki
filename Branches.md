# Branches

## Branch Types

There are four basic types of branches in Git: local, local tracking, (local) remote tracking, and remote.

### Local Branches
These are normal branches in Git.  They have nothing to do with any remote repo.  You can make one by saying
```
git branch <branch>
```

You can switch to using the branch via
```
git checkout <branch>
```

If you'd like to create and checkout a branch in one command, then
```
git checkout -b <branch>
```

Even though you can make aliases for Git subcommands, I recommend this Bash alias in your `.bashrc`:
```
alias cob='git checkout -b'
```

### Local Tracking Branches

A local tracking branch is a local branch that has been set up to track a (still local) remote tracking branch.

There are a few ways to cause a local tracking branch to exist
```
git push -u <remote> <branch>
git branch --set-upstream-to <remote> <branch>
git checkout -t <remote>/<branch>
```
### (Local) Remote Tracking Branches

These are copies of remote branches that come down into your repo when you clone or fetch from a remote repo.
They are stored in `.git/refs/remotes/<remote>/*`.  You generally refer to them in commands as `<remote>/<branch>`.

Note that when you clone a repo, all of its branches are copied to your repo as (local) remote tracking branches.  Only the default branch in the remote repo is set as a local tracking branch.  Usually this is the `master` branch.
So, `master` -> `origin/master` -> local master branch in origin.
That is, local tracking branch -> remote tracking branch -> remote branch.

### Remote Branches
These are branches in other repos.  They are local branches with respect to *those* repos.

## Working with Branches

### Creating a Branch
```
git branch <branch>
```

### Checking Out a Branch
```
git checkout <branch>
```

### Creating and Checking Out a Branch
```
git checkout -b <branch>
```

### Deleting a Local Branch
```
git branch -d <branch>
git branch -D <branch>
```

### Deleting a Remote Branch
```
git push <remote> :<remote branch>
```






#####branch
A ref to a leaf commit.  It implies all the other commits reachable from its leaf commit.  Branches are stored in `.git/refs/heads/`.  You can see they simply are a file containing the SHA-1 hash of a commit object (a commit id).
Because this is all a branch is, you can create them instantly in Git.  You are encouraged to do so.

#####commit
A snapshot/revision of your working tree at some point in time.  Also has a ref to its previous commit(s), author, committer, time authored, time committed.  The previous commit(s) are parent commits.  Typically, there is only one parent commit.  Whatever HEAD points to at time of commit general becomes the parent of the new commit.  The new commit is created from whatever is in the stage.

#####detached HEAD
A repo state in which HEAD is not pointing to the same place as any branch.  You should not commit when in this state.  Generally, you want to be in this state when reviewing past repo states in a read-only manner.  For example, you might checkout a specific tag for a release from `master` to build it.

#####HEAD
The commit ref to the commit that is currently being operated on.  The operation history of where HEAD has pointed can be seen using `git reflog`.

#####index
The stage.

#####master
Typically the initial branch in a repo.  Generally only solid release-worthy code should be merged with `master`.  Work in progress should go on a topic branch that is then merged with the `develop` branch which then becomes a `release` branch which is then merged with `master` after extensive testing.

#####repo
A collection of commits, references to commits, and references to remote repos.  It is actually the `.git` subfolder of your working directory.

#####stage
The staging area, aka index.  The place where a commit is composed before it is committed.

#####tag
Like a branch, it is a named commit ref.  Unlike a branch, it does not move as new commits are made.  An annotated tag is a tag with bonus info in it.

#####working directory
Same as working tree.

#####working tree
Your working directory.  The directory in which the `.git` subdir lives.  A bare repo does not have one.
This is where you modify files before staging them to commit.









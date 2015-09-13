#####branch
A ref to a leaf commit.  It implies all the other commits reachable from its leaf commit.  Branches are stored in `.git/refs/heads/`.  You can see they simply are a file containing the SHA-1 hash of a commit object (a commit id).
Because this is all a branch is, you can create them instantly in Git.  You are encouraged to do so.

#####commit
A commit consists of
* A snapshot/revision of your working tree at some point in time.  I.e., a tree object.  
* Ref(s) to its parent commit(s).
* Author; date authored.
* Committer; date committed time authored.
* A commit message.

The parent commit(s) are previous commits in time.  Typically, there is only one parent commit.  Whatever HEAD points to at time of commit general becomes the parent of the new commit.  The new commit is created from whatever is in the stage.

#####dangling commit
A commit that is no longer reachable on any branch.  Git's garbage collection will automatically delete these eventually, so be careful if you create one.

#####detached HEAD
A repo state in which HEAD is not pointing to the same place as any branch.  You should not commit when in this state.  Generally, you want to be in this state when reviewing past repo states in a read-only manner.  For example, you might checkout a specific tag for a release from `master` to build it.

#####HEAD
The commit ref to the commit that is currently being operated on.  The operation history of where HEAD has pointed can be seen using `git reflog`.

#####index
The stage.

#####merge commit
A commit with multiple parent commits.  It is the result of doing a recursive merge.  Yes, it can have more than two parents.  A fast-forward merge does not create a merge commit.  Thus you lose any history of a merge ever occurring.

#####master
Typically the initial branch in a repo.  Generally only solid release-worthy code should be merged with `master`.  Work in progress should go on a topic branch that is then merged with the `develop` branch which then becomes a `release` branch which is then merged with `master` after extensive testing.

#####octopus merge
A merge of more than two branches.  Results in a merge commit with 3+ parent commits.  Rarely done.

#####repo
A collection of commits, references to commits, and references to remote repos.  It is actually the `.git` subfolder of your working directory.

#####root commit
A commit which has no parent.  Generally the first commit in a repo.  You can create new root commits in a repo via `git checkout --orphan`.  Thus, instead of a commit DAG, you have a commit DAG forest.  Essentially, you have multiple repos within a single repo.

#####stage
The staging area, aka index.  The place where a commit is composed before it is committed.

#####tag
Like a branch, it is a named commit ref.  Unlike a branch, it does not move as new commits are made.  An annotated tag is a tag with bonus info in it.

#####tree object
An object in Git's database representing the state of a directory.  Well, really it's just one node of a tree, but it implies all the stuff it is indirectly attached to.

#####blob
Essentially a file in Git's database.  The name comes from the term "Binary Large OBject" used in databases.
These are the leaves in Git's trees.  That is, blobs are stored in trees like files are stored in directories.

#####working directory
Same as working tree.

#####working tree
Your working directory.  The directory in which the `.git` subdir lives.  A bare repo does not have one.
This is where you modify files before staging them to commit.









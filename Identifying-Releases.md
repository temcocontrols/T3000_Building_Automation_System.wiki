Which version is release x.y.z?

We need a method to identify a commit with the name of a release.

There are two methods.

1.  Create a new commit with a very few small changes from the version we want to release.  Label the commit with the version name.  This will be our release.  ( This is the technique used for version 110 commit 801fda9e183e482f76b760611afc0a75f2685ca3 )

2.  Tag the version we want to release.  [Here is a description ](http://www.arlocarreon.com/blog/git/adding-git-tags-to-your-commit-history/) of how this is accomplished.

What are the PROs and CONs

### New Commit PRO

* Simple to do, using techniques everyone already knows.
* Version clearly visible in commit history.
* Obvious place to put code changes to update version display in application.

### New Commit CON

* We still need to use the SHA numbers to refer to a version.
* Lots of logically unnecessary commits.  Sometimes tiny extra branches will be created.
* Without special care, unintended code changes will be committed with the version label commit.  This might break the release, or create merge nightmares.

### Tag PRO

* The version can be referred to by the release name, rather then the SHA number
* No extra commits or branches

### Tag CON

*  A special technique is required, using the command line interface ( which some find intimidating )
*  Tags are not visible in commit history.  ( Complain to GitHub!!! )




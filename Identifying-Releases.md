Which version is release x.y.z?

We need a method to identify a commit with the name of a release.

There are two methods.

### 1.  Create a new commit

 This should have a very few small changes from the version we want to release.  Label the commit with the version name.  This will be our release.  ( This is the technique used for version 110 commit 801fda9e183e482f76b760611afc0a75f2685ca3 )

### 2.  Tag the version we want to release.

To do this you need the SHA of the version to be tagged.  You get this from the GitHub webpage, or from the GitHub On Windows application, or from the command line.  Then you use the command line to tag the version, and push the new tag back to GitHub.  Like this:

<pre>
git log --pretty=oneline                                    # list version SHAs

git tag v110 801fda9e183e482f76b760611afc0a75f2685ca3       # tag version 801fda9e... with v110

git push origin --tags                                      # push the new tag back to Github
</pre>

The tags can be found on Github in their own tab on the right.  Each tag gives you the option to browse the commit, or download the code as a zip file.

The really neat thing is that now you can use the version name whenever you used to have to use the SHA



What are the PROs and CONs?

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
* Tagged versions can be browsed and downloaded from Github

### Tag CON

*  A special technique is required, using the command line interface ( which some find intimidating )




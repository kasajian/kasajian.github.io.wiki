### To push your changes to the origin (where you cloned from):
    git push

A git push will find the commits you have on your local branch that the corresponding branch on the origin server does not have, and send them to the remote repository.

By default, all pushes must cause a fast-forward merge on the remote repository. If there is any divergence between your local branch and the remote branch, your push will be rejected. 

### Push an existing repository from the command line

    git remote add origin <url-to-remote>
    git push -u origin master

Reference `<url-to-remote>` can look something like this:

    https://github.com/<username>/<repository name>.git


### Push changes after a bunch of commits.
After you've made a bunch of commits on the master branch, and you want to push back to origin, just type

    git push

If you want squash all of your local commits into a single commit before a push, do this before doing a fetch or pull.

    git rebase -i origin/master

Replace origin/master to the commit id you want to start from.

Git will then prompt you with an editor twice.  The first, you'll see a list of your commits, like this:

    pick 01d1124 ....
    pick 6340aaa ...
    pick ebfd367 ...
    pick 30e0ccb ...

They are listed top to bottom in chronological order.  Change all but the first 'pick' to 'squash'.  It will end up looking lie this:

    pick 01d1124 ....
    squash 6340aaa ...
    squash ebfd367 ...
    squash 30e0ccb ...

Close the editor.   Git will do stuff then prompt you again to write a comment that represents all the commits.

Then you can do the fetch/pull/push

Source: http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html

***
##### References
* [[Git Use Cases]]
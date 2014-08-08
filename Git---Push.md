### To push your changes to the origin (where you cloned from):
    git push

A git push will find the commits you have on your local branch that the corresponding branch on the origin server does not have, and send them to the remote repository.

By default, all pushes must cause a fast-forward merge on the remote repository. If there is any divergence between your local branch and the remote branch, your push will be rejected. 

### Push an existing repository from the command line

    git remote add origin <url-to-remote>
    git push -u origin master

Reference `<url-to-remote>` can look something like this:

    https://github.com/<username>/<repository name>.git

***
##### References
* [[Git Use Cases]]
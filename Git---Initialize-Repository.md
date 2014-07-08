### Create a new local repository
- CD into directory and type:

    `git init`

##### Technical details:
  This creates `.git` folder, where the entire repository will reside.

### Create a new local repository and push it to a remote

    touch README.md
    git init
    git add README.md
    git commit -m "first commit"
    git remote add origin https://github.com/<username>/<repository name>.git
    git push -u origin master


***
##### References
* [[Git Use Cases]]
When you want to inspect exactly what changes are in a pull request (PR), but in your own locally working directory, as if those changes were local modified, you can use the procedure below.

You will need to use the git command-line tool.

Assumptions for this examples:

- The private branch for your PR is (or will be): `MyFeature`
- The code is to be eventually merged to the Dev branch, on the origin remote

There are three steps.

First, checkout master locally:

`git checkout master`

Second, get the list of files that have changed, and put them in local temporary file: `x.out.txt`

`git diff --name-only master...MyFeature > x.out.txt`

The three dots are important.

Third step: now that we have the list of changed files stored in `x.out.txt`, let’s update the current workspace with versions of those files from the feature branch (`MyFeature`):

`git checkout feature/MyFeature --pathspec-from-file=x.out.txt`

That’s it.  In Visual Studio, you will now see see the changed files staged off of `master`.

If you’re using git bash, you can actually combine steps 2 and 3 in a single command, and avoid creating the `x.out.txt` file.  Just do:

`git checkout MyFeature -- $(git diff --name-only master...MyFeature)`

### Alternative, using a Patch file

Use the git diff command to create a patch containing all the changes

`git diff master...MyFeature > x.out.patch`

Again, make sure you use three dots.

Now, checkout `master`, and then issue the git apply command:

`git apply x.out.patch`

### Using external diff tool

If you have an external diff tool configured for git, such as [Beyond Compare](https://www.scootersoftware.com/kb/vcs#gitwindows), you can simply issue a git difftool command to see all the changes.  This step doesn’t change anything in your local git environment.  For the following command, “bc” is configured as the tool-name for Beyond Compare:

`git difftool -d -t bc master...MyFeature`

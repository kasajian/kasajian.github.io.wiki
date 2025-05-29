When you’re evaluating someone else’s PR, it would be convenient to check-out the same set of files locally so you can use the Visual Studio / or Visual Studio Code, diff system to compare the changes.

If the branch of the PR doesn’t have any back-merges from main, this is easy.  All you have to do is checked out their branch locally and then do a “mixed reset” to where they started, namely the comment just before their first commit.

However, if they had also did back-merges, this will also produce files from the back-merges, which you don’t want.  What you really want is the same exact files that you see in a PR, which is a diff between their branch and main.

Here’s an example of how to do this.  Let’s assume their branch is called pr_branch, and the main branch is origin/main.

First, create a new throw-away branch for yourself. Let’s called it pr_temp

    git checkout -B pr_temp origin/main

Next, create a patch file that contains the diff:

    git diff origin/main...pr_temp > pr_temp.patch

Make sure you use three dots.  You can specify a full path for pr_temp.patch if you want the file stored somewhere else.

Next, apply the patch to your local temporary branch:

    git apply pr_temp.patch

(you can get rid of the file after this)

At this point, the files are checked-out and should appear in the changes view in Visual Studio.
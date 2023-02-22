If you've never heard of the terms `git` and `GitHub`, or always wonder how to pull changes while you tons of uncommited changes, this tutorial is for you :smiley:   

In a nutshell, `git` is version control software that keeps track of the changes you make - such that you can understand what happened / revert changes if you broke your code - and allow several people to work together on the same project by taking care of "merging" their individual developments and "resolving conflicts" if need be.

`GitHub` is online tool where you can safely store or share your code. In case your laptop dies, the code is still available on the GitHub servers, and anyone you wish to share the code with can download your code from GitHub.


<br></br>
## Create/setup your git account
If you haven't done it already, create and setup your git account by following the instructions in [Setup your git account](Setup-your-git-account). Replace username by your user name in the command lines in this page.


<br></br>
## Git basics

### Create a repository
Go to your GitHub account on your browser (https://github.com/username) and create a new repo called `git_tutorial`. You can make it private for the purpose of this tutorial.

### Clone a repository
Now log in on the T3 and go to your `tutorials` directory that was created in the [Getting familiar with the terminal and command lines](Getting-familiar-with-the-terminal-and-command-lines) tutorial, or create it if you skipped this tutorial.   
Now let's clone to repo (short for repository):
```bash
git clone git@github.com:username/git_tutorial.git
```

You should see the following message:
```
Cloning into 'git_tutorial'...
warning: You appear to have cloned an empty repository.
```
Don't worry, it's normal that your repo is empty at this stage!

Go into your repo:
```bash
cd git_tutorial
```

### Make the main branch
This step is only to be done for this tutorial. If the repo already exists, then the main branch already exists.
Let's create the main branch:
```bash
git checkout -b main
```
You should see
```
Switched to a new branch 'main'
```

### Your first commit!
Create a file
```bash
echo "git_tutorial" > README.md
```

You can see that this file is not tracked and cannot be committed yet:
```bash
git status
```

You should see
```
$ git status
# On branch main
#
# Initial commit
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#
#	README.md
nothing added to commit but untracked files present (use "git add" to track)
```

Add this file to the list of files to track for commits:
```bash
git add README.md
```

You can check that it has indeed been added to the list of tracked files:
```bash
git status
```
gives
```
# On branch main
#
# Initial commit
#
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#
#	new file:   README.md
#
```

Now commit the changes:
```bash
git commit -m "First commit" README.md
```
**Note: The text after -m is essential, it describes your commit. Try to use short and accurate description. Text like `-m "change"` are prohibited.**

**Note 2: You do not need to add `README.md` in this last command. `git commit -m "First commit"` will commit all files that are in the list of tracked files and that have changed. This is useful if you have multiple changes and only make a commit for some of the modified files.**

This commit has only been registered on your **local** branch on the T3 machine. To save the changes on GitHub, you need to push it to your **remote** branch. You can check that a remote destination already exists:
```bash
git remote -v
```
shows
```
origin	git@github.com:username/git_tutorial.git (fetch)
origin	git@github.com:username/git_tutorial.git (push)
```
This is where we created the repo. The name of the remote is called `origin`.

Let's push the changes:
```bash
git push origin main
```

You can now go to the repo on GitHub and see that the commit has been pushed.


### Make your development branch
It is advised to never push directly to the main branch, because there is no code review and it is harder to solve conflicts / changes can erased if force pushing. **Never force push!!!**

Instead what we do is to create a development branch. Let's create our development branch! Replace username by your username or name in this command line:
```bash
git checkout -b devel_username
```

You can check the different local and remote branches by doing:
```bash
git branch -a
```

Let's create a new file:
```bash
echo 'echo Hello World!' > hello_world.sh
```
which you must add and commit. Try not to look at the solution yet!
<details>
<summary>Solution</summary>
<br>
<pre>
git add hello_world.sh
git commit -m "Adding hello world" hello_world.sh
</pre>
</details>

Now we can push this new branch to the remote! Replace username by your name/username.
```bash
git push origin devel_username
```
You should see that a new branch has been created:
```
Counting objects: 4, done.
Delta compression using up to 72 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 307 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
remote: 
remote: Create a pull request for 'devel_username' on GitHub by visiting:
remote:      https://github.com/username/git_tutorial/pull/new/devel_username
remote: 
To git@github.com:username/git_tutorial.git
 * [new branch]      devel_username -> devel_username
```

### Make your first PR!
But your changes have not been added to the main branch, for this you need to do a merge request (aka pull request, or PR), as instructed in the above message. Copy the link in the text above (replacing by your username of course!) in your browser to make the PR. You can change the title and add a description if you wish. When you are done, click on `Create pull request`.

![Screenshot from 2023-02-22 12-01-02](https://user-images.githubusercontent.com/69905035/220604279-1f0be679-2bbf-4755-b9f9-ee49e30cedbc.png)

At this stage, another team member should review your changes, approve them and merge your PR. For this tutorial we will merge the PR ourselves. Click on `Merge pull request` and `Confirm merge`. Click on `Code`, you should now see your `hello_world.sh` file on the remote branch main!

### Resolve your first conflict!
Let's imagine that a colleague decided to write different than yours and make a PR. There will be a conflict!
We will here simulate such a situation:
```bash
git checkout main
git checkout -b devel_colleague
echo 'echo Hello Crowd!' > hello_world.sh
git add hello_world.sh
git commit -m "Adding hello crowd" hello_world.sh
git push origin devel_colleague
```
Open a PR from `devel_colleague` to `main`. You should see `Can't automatically merge`.

![Screenshot from 2023-02-22 12-12-05](https://user-images.githubusercontent.com/69905035/220604182-4f0763cf-cd2b-4ce4-b523-bc862b1d21a3.png)

Click on `Create pull request`. You can now see that the `Merge pull request` is frozen, you cannot merge your colleague changes. Click on `Resolve conflicts`.

![Screenshot from 2023-02-22 12-15-43](https://user-images.githubusercontent.com/69905035/220604774-b57959f5-e48c-4465-ad99-03fdda3b53a4.png)

You should see:

![Screenshot from 2023-02-22 12-17-13](https://user-images.githubusercontent.com/69905035/220605062-2b289b8b-98ae-47c6-951d-5290531a76ed.png)

You review the conflict and decide that you code makes the most sense. So let's keep your code by editing the code on the online editor:

![Screenshot from 2023-02-22 12-18-17](https://user-images.githubusercontent.com/69905035/220605310-0d5961cc-f5ca-459f-99e5-53076376c128.png)

and click on `Mark as resolved` and `Confirm merge`. Click on `Merge pull request` and `Confirm merge`.

Note that you can also do the same in the terminal by pulling changes! Instructions are provided by git after you pulled.
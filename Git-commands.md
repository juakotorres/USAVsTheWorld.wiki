# How to insert your name/email to your Git workspace

Go to your working directory and put the following commands: 

```bash
$ git config --global user.name "<your github user>"
$ git config --global user.name "<your github primary e-mail>"
```

# How to create a new branch

You surely want to participate right away! But we're implementing a GitFlow-like working flow, which implies that `master` (production) and `development` (testing) branches are locked.

Fortunately, you can always create new branches to do your job.

You'll generally want to branch from `development`, as there is our most updated-but-not-stable work.
* First, go to that branch: 
```bash
$ git checkout development
```

* Next, pull the latest changes 
```bash
$ git fetch && git merge
```
(You can also do `git pull origin development` if you're comfortable with that)

* Finally, branch out
```bash
$ git checkout -b <your branch's name>
```

# How to upload your changes to GitHub
* Verify whether you have changes by running
```bash
$ git status
```

If you have modified files (of course you have them, otherwise you wouldn't upload your *changes*), add them
```bash
$ git add -A
```

* Next, you have to commit your changes with a message
```bash
$ git commit -m "<your message>"
```

* Finally, push your changes to GitHub
```bash
$ git push origin <your branch>
```

# How to bring changes from `development`
## Rebase
*Development* branch can always change, so if you branched out on day 24 and today is day 28, `development` won't be the same.
Probably, you already have work in your branch, so, before making your *pull request*, you have to bring those changes from `development` to your branch.

That means that you have to *rebase* from `development`, so you can have `development`'s latest changes while also having your work. You can do that with the following command:

```bash
$ git rebase development
```

If your changes don't conflict with `development`, you're good to go.
Else, Git will alert you of conflicts, that you have to manually solve. 
For that, you can do the following:
* Solve your conflicts
* Run 
```bash
$ git add -A
$ git rebase --continue
```

## Merge
Another (more popular way) is to straightforwardly *merge* `development` in your branch by pulling it
```bash
$ git pull origin development
```
If your changes don't conflict with `development`, you're good to go.
Else, you'll have to solve them **and** create a new commit
```
$ git add -A 
$ git commit -m "Fix merge of <message>"
```

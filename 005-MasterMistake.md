# Committing to master directly - a mistake

We will try this scenario:
1. anadi-teemup will make a change in master and try to commit directly to master
2. The commit will fail to the remote on push
3. anadi-teemup will reset the local to master
4. anadi-teemup will convert the master branch to a dev-at2
5. anadi-teemup will create a pull request, ask am to review and ag to merge


This will further devolve into Pull Request Tutorial
1. anadi will review on UI
2. anadi will review on command line
3. anadi-github will review and reject on UI
4. anadi-github will review and reject on command line
5. anadi-github will review and merge on UI
6. anadi-github will review and merge on command line

## Make a mistake
1. anadi-teemup pulls master:

```bash
$ git clone git@github.com-at:anadi-github/mylog.git
```

2. anadi-teemup makes an addition to last line of README.md
```bash
$ vim README.md 
#make the change and save it

```

3. anadi-teemup tries to commit
```bash
$ git add .
$ git commit -m "trying to add to master"
$ git push origin master
Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 355 bytes | 355.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote: error: GH006: Protected branch update failed for refs/heads/master.
remote: error: At least 1 approving review is required by reviewers with write access.
To github.com-at:anadi-github/mylog.git
 ! [remote rejected] master -> master (protected branch hook declined)
error: failed to push some refs to 'git@github.com-at:anadi-github/mylog.git'
$ git log
commit e205a8efc0dc8859647801b9dccb3ace4b9a31dd (HEAD -> master)
Author: anadi-teemup <anadi.teemup@gmail.com>
Date:   Mon Dec 30 23:24:15 2019 +0530

    trying to add to master

commit 46ee6465f4b0ac572dd8043102730cc0d8342a46 (origin/master, origin/HEAD)
Merge: 966f36a 74cf13e
Author: anadi-github <58594835+anadi-github@users.noreply.github.com>
Date:   Mon Dec 30 23:15:32 2019 +0530

    Merge pull request #1 from anadi-github/dev_ag1

    dev_ag1 is merged to master

commit 74cf13e97d2d58c5b9f3dcbe32e0e9ed287bf8af (origin/dev_ag1)
Author: anadi <mishra.anadi@gmail.com>
Date:   Sat Dec 7 23:03:58 2019 +0530

    Merged master to dev_ag1 and deleted master local branch

commit ca82e841e4ef3aa51e3fd9c0a91dd569188d8102
Author: anadi <mishra.anadi@gmail.com>
Date:   Sat Dec 7 22:41:24 2019 +0530

$ git status
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

## Create and move the commit to a new dev branch

``` bash
$ git branch dev_at2 HEAD~1

$ git branch
  dev_at2
* master

$ git checkout dev_at2
Switched to branch 'dev_at2'

$ git log
commit 46ee6465f4b0ac572dd8043102730cc0d8342a46 (HEAD -> dev_at2, origin/master, origin/HEAD)
Merge: 966f36a 74cf13e
Author: anadi-github <58594835+anadi-github@users.noreply.github.com>
Date:   Mon Dec 30 23:15:32 2019 +0530

    Merge pull request #1 from anadi-github/dev_ag1

    dev_ag1 is merged to master

commit 74cf13e97d2d58c5b9f3dcbe32e0e9ed287bf8af (origin/dev_ag1)
Author: anadi <mishra.anadi@gmail.com>
Date:   Sat Dec 7 23:03:58 2019 +0530

$ git checkout dev_at2
Switched to branch 'dev_at2'

$ git cherry-pick e205a8efc0dc8859647801b9dccb3ace4b9a31dd
[dev_at2 fda4e21] trying to add to master
 Date: Mon Dec 30 23:24:15 2019 +0530
 1 file changed, 2 insertions(+)

```
Understand: cherry-pic command moved the head of master branch (where the offending commit was) to head of dev_at2. Remember, dev_at2 doesn't even exist on remote, and local master is one step ahead of remote master.

## Final fix to local repo
Local master has to be moved back by HEAD~1 to fix the local repo and bring it in sync to remote.

```bash
$ git checkout master
$ git fetch origin
$ git reset --hard origin/master
$ git log # will show cherry-picked commit isnt the head of the master anymore.
```

Now the new branch has to be pushed to origin:
```bash
# make any more changes to README you need to do and then commit it.

# git push origin dev_at2
Counting objects: 6, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (6/6), done.
Writing objects: 100% (6/6), 710 bytes | 710.00 KiB/s, done.
Total 6 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 1 local object.
remote:
remote: Create a pull request for 'dev_at2' on GitHub by visiting:
remote:      https://github.com/anadi-github/mylog/pull/new/dev_at2
remote:
To github.com-at:anadi-github/mylog.git
 * [new branch]      dev_at2 -> dev_at2

```

Local is now perfectly in sync with remote, a new pull request for dev_at2 can be created too.

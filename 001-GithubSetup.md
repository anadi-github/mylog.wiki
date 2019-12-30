# 001 - Github Setup

## Collaborators

Created users with emails:
* anadi 
* anadi-github
* anadi-teemup

## Repo Creation

Actor: anadi-github 
* Created the mylog repo
* Added collaborators anadi and anadi-teemup.


### Repo Settings Options

Actor: anadi-github

On Page: https://github.com/anadi-github/mylog/settings

On the Settings tab of repo > options selected the following:
* Wikis
* Restrict editing to collaborators
* Issues
* Projects
* Security Alerts
* Allow Merge Commits
* Allow Squash Merging
* Allow Rebase Merging

### Repo Settings Branches

Actor: anadi-github

On: https://github.com/anadi-github/mylog/settings/branches

Click on Add Rule.

* Branch Name Pattern: master
* Check Require Pull Request Review before merging.
* Save Changes.

Due to this setup, if someone directly tries to checkin code to master branch, will see this message:

```
Repository ssh://git@github.com/anadi-github/mylog.git

protected branch hook declined
error: GH006: Protected branch update failed for refs/heads/master.
error: At least 1 approving review is required by reviewers with write access.
```

### anadi-teemup tries to commit directly to master

See [Checking into master directly](005-MasterMistake)

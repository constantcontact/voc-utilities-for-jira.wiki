Contributor Setup

Follow the first few steps in this tutorial to install and run the Atlassian Plugin SDK https://developer.atlassian.com/display/DOCS/Set+up+the+Atlassian+Plugin+SDK+and+Build+a+Projecthttp://blogs.atlassian.com/2012/11/introducing-atlassian-plugin-sdk-4-1-the-ultimate-edition/
If on a Mac (El Capitan) add the following to ~.bach_profile to create the $JAVA_HOME system variable. Test it with  echo $JAVA_HOME in terminal.

```markdown
`export JAVA_HOME="$(/usr/libexec/java_home)"`
```
Fork repository each of the repositories in the table above from the qa-selenium org in github and clone your fork locally.
Create a folder in your home directory to clone each of these projects into (e.g. ~./ctct_jira_utilities).
If you want to pull from the qa-selenium repo and push to your fork, then edit your local repo's .git/config to have this for the[remote "origin"] section
```markdown
url = git@github.roving.com:constantcontact/voc-utilities-for-jira.git
fetch = +refs/heads/*:refs/remotes/origin/*
pushurl = ssh://git@github.roving.com:your-user-name-here/voc-utilities-for-jira.git
push = refs/heads/*:refs/heads/*
```
git checkout development (or whatever branch you're working on)

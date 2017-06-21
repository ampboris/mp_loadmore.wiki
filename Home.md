20/06/2017  11:25 AM    <DIR>          mywxxcxproject
20/06/2017  09:21 AM    <DIR>          weapp-51MingXingTu
               0 File(s)              0 bytes
               5 Dir(s)  189,829,992,448 bytes free

C:\Temp\test>cd mp_loadmore

C:\Temp\test\mp_loadmore>git commit -a -m "intital commit"
On branch master

Initial commit

Untracked files:
        .DS_Store
        app.js
        app.json
        app.wxss
        assets/
        pages/
        third/
        utils/

nothing added to commit but untracked files present

C:\Temp\test\mp_loadmore>git add -a
error: unknown switch `a'
usage: git add [options] [--] <pathspec>...

    -n, --dry-run         dry run
    -v, --verbose         be verbose

    -i, --interactive     interactive picking
    -p, --patch           select hunks interactively
    -e, --edit            edit current diff and apply
    -f, --force           allow adding otherwise ignored files
    -u, --update          update tracked files
    -N, --intent-to-add   record only the fact that the path will be added later
    -A, --all             add changes from all tracked and untracked files
    --ignore-removal      ignore paths removed in the working tree (same as --no-all)
    --refresh             don't add, only refresh the index
    --ignore-errors       just skip files which cannot be added because of errors
    --ignore-missing      check if - even missing - files are ignored in dry run


C:\Temp\test\mp_loadmore>git add --a

C:\Temp\test\mp_loadmore>git status
On branch master

Initial commit

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

        new file:   .DS_Store
        new file:   app.js
        new file:   app.json
        new file:   app.wxss
        new file:   assets/.DS_Store
        new file:   assets/images/iconfont-about-active.png
        new file:   assets/images/iconfont-about.png
        new file:   assets/images/iconfont-backdrop.png
        new file:   assets/images/iconfont-demo-active.png
        new file:   assets/images/iconfont-demo.png
        new file:   assets/images/iconfont-dialog.png
        new file:   assets/images/iconfont-loading.png
        new file:   assets/images/iconfont-rater.png
        new file:   assets/images/iconfont-toast.png
        new file:   assets/styles/style.wxss
        new file:   assets/styles/weui.wxss
        new file:   pages/.DS_Store
        new file:   pages/hospital/hospital.js
        new file:   pages/hospital/hospital.json
        new file:   pages/hospital/hospital.wxml
        new file:   pages/hospital/hospital.wxss
        new file:   pages/hospital/result.js
        new file:   pages/hospital/result.json
        new file:   pages/hospital/result.wxml
        new file:   pages/hospital/result.wxss
        new file:   pages/index/index.js
        new file:   pages/index/index.json
        new file:   pages/index/index.wxml
        new file:   pages/index/index.wxss
        new file:   pages/logs/logs.js
        new file:   pages/logs/logs.json
        new file:   pages/logs/logs.wxml
        new file:   pages/logs/logs.wxss
        new file:   third/toast.wxml
        new file:   third/wux.js
        new file:   third/wux.wxss
        new file:   utils/urlStr.js
        new file:   utils/util.js


C:\Temp\test\mp_loadmore>git commit -a -m "intital commit"
[master (root-commit) 67321cc] intital commit
 Committer: unknown <liqbs2@AF330619.au.amp.local>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 38 files changed, 2414 insertions(+)
 create mode 100644 .DS_Store
 create mode 100644 app.js
 create mode 100644 app.json
 create mode 100644 app.wxss
 create mode 100644 assets/.DS_Store
 create mode 100644 assets/images/iconfont-about-active.png
 create mode 100644 assets/images/iconfont-about.png
 create mode 100644 assets/images/iconfont-backdrop.png
 create mode 100644 assets/images/iconfont-demo-active.png
 create mode 100644 assets/images/iconfont-demo.png
 create mode 100644 assets/images/iconfont-dialog.png
 create mode 100644 assets/images/iconfont-loading.png
 create mode 100644 assets/images/iconfont-rater.png
 create mode 100644 assets/images/iconfont-toast.png
 create mode 100644 assets/styles/style.wxss
 create mode 100644 assets/styles/weui.wxss
 create mode 100644 pages/.DS_Store
 create mode 100644 pages/hospital/hospital.js
 create mode 100644 pages/hospital/hospital.json
 create mode 100644 pages/hospital/hospital.wxml
 create mode 100644 pages/hospital/hospital.wxss
 create mode 100644 pages/hospital/result.js
 create mode 100644 pages/hospital/result.json
 create mode 100644 pages/hospital/result.wxml
 create mode 100644 pages/hospital/result.wxss
 create mode 100644 pages/index/index.js
 create mode 100644 pages/index/index.json
 create mode 100644 pages/index/index.wxml
 create mode 100644 pages/index/index.wxss
 create mode 100644 pages/logs/logs.js
 create mode 100644 pages/logs/logs.json
 create mode 100644 pages/logs/logs.wxml
 create mode 100644 pages/logs/logs.wxss
 create mode 100644 third/toast.wxml
 create mode 100644 third/wux.js
 create mode 100644 third/wux.wxss
 create mode 100644 utils/urlStr.js
 create mode 100644 utils/util.js

C:\Temp\test\mp_loadmore>git status
On branch master
Your branch is based on 'origin/master', but the upstream is gone.
  (use "git branch --unset-upstream" to fixup)

nothing to commit, working directory clean

C:\Temp\test\mp_loadmore>git push
warning: push.default is unset; its implicit value is changing in
Git 2.0 from 'matching' to 'simple'. To squelch this message
and maintain the current behavior after the default changes, use:

  git config --global push.default matching

To squelch this message and adopt the new behavior now, use:

  git config --global push.default simple

When push.default is set to 'matching', git will push local branches
to the remote branches that already exist with the same name.

In Git 2.0, Git will default to the more conservative 'simple'
behavior, which only pushes the current branch to the corresponding
remote branch that 'git pull' uses to update the current branch.

See 'git help config' and search for 'push.default' for further information.
(the 'simple' mode was introduced in Git 1.7.11. Use the similar mode
'current' instead of 'simple' if you sometimes use older versions of Git)

Username for 'https://github.com': ampboris
Password for 'https://ampboris@github.com':
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/ampboris/mp_loadmore.git/'

C:\Temp\test\mp_loadmore>git push
warning: push.default is unset; its implicit value is changing in
Git 2.0 from 'matching' to 'simple'. To squelch this message
and maintain the current behavior after the default changes, use:

  git config --global push.default matching

To squelch this message and adopt the new behavior now, use:

  git config --global push.default simple

When push.default is set to 'matching', git will push local branches
to the remote branches that already exist with the same name.

In Git 2.0, Git will default to the more conservative 'simple'
behavior, which only pushes the current branch to the corresponding
remote branch that 'git pull' uses to update the current branch.

See 'git help config' and search for 'push.default' for further information.
(the 'simple' mode was introduced in Git 1.7.11. Use the similar mode
'current' instead of 'simple' if you sometimes use older versions of Git)

Username for 'https://github.com': ampboris
Password for 'https://ampboris@github.com':
No refs in common and none specified; doing nothing.
Perhaps you should specify a branch such as 'master'.
Everything up-to-date

C:\Temp\test\mp_loadmore>git status
On branch master
Your branch is based on 'origin/master', but the upstream is gone.
  (use "git branch --unset-upstream" to fixup)

nothing to commit, working directory clean

C:\Temp\test\mp_loadmore>git pull
Your configuration specifies to merge with the ref 'master'
from the remote, but no such ref was fetched.

C:\Temp\test\mp_loadmore>git branch --unset-upstream

C:\Temp\test\mp_loadmore>git pull
There is no tracking information for the current branch.
Please specify which branch you want to merge with.
See git-pull(1) for details

    git pull <remote> <branch>

If you wish to set tracking information for this branch you can do so with:

    git branch --set-upstream-to=origin/<branch> master


C:\Temp\test\mp_loadmore>git branch
* master

C:\Temp\test\mp_loadmore>git branch --set-upstream-to=origin/master master
error: the requested upstream branch 'origin/master' does not exist
hint:
hint: If you are planning on basing your work on an upstream
hint: branch that already exists at the remote, you may need to
hint: run "git fetch" to retrieve it.
hint:
hint: If you are planning to push out a new local branch that
hint: will track its remote counterpart, you may want to use
hint: "git push -u" to set the upstream config as you push.

C:\Temp\test\mp_loadmore>git push -u
warning: push.default is unset; its implicit value is changing in
Git 2.0 from 'matching' to 'simple'. To squelch this message
and maintain the current behavior after the default changes, use:

  git config --global push.default matching

To squelch this message and adopt the new behavior now, use:

  git config --global push.default simple

When push.default is set to 'matching', git will push local branches
to the remote branches that already exist with the same name.

In Git 2.0, Git will default to the more conservative 'simple'
behavior, which only pushes the current branch to the corresponding
remote branch that 'git pull' uses to update the current branch.

See 'git help config' and search for 'push.default' for further information.
(the 'simple' mode was introduced in Git 1.7.11. Use the similar mode
'current' instead of 'simple' if you sometimes use older versions of Git)

Username for 'https://github.com': ampboris
Password for 'https://ampboris@github.com':
No refs in common and none specified; doing nothing.
Perhaps you should specify a branch such as 'master'.
Everything up-to-date

C:\Temp\test\mp_loadmore>git push -u origin master
Username for 'https://github.com': ampboris
Password for 'https://ampboris@github.com':
Counting objects: 47, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (46/46), done.
Writing objects: 100% (47/47), 28.50 KiB | 0 bytes/s, done.
Total 47 (delta 3), reused 0 (delta 0)
remote: Resolving deltas: 100% (3/3), done.
To https://github.com/ampboris/mp_loadmore.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.

C:\Temp\test\mp_loadmore>git status
On branch master
Your branch is up-to-date with 'origin/master'.

nothing to commit, working directory clean

C:\Temp\test\mp_loadmore>git pull
Already up-to-date.

C:\Temp\test\mp_loadmore>

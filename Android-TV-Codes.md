
https://source.android.com/setup/develop

# Repo
Repo unifies Git repositories when necessary, performs uploads to the Gerrit revision control system, and automates parts of the Android development workflow. Repo comes in two parts: The Repo Launcher you download from git-repo-downloads is the first part. It is a Python script that knows how to initialize a checkout and download the second part, the full Repo tool. The full Repo tool is by default in $SRCDIR/.repo/repo/... and receives forwarded commands from the downloaded Repo Launcher.

Repo isn't meant to replace Git, only to make it easier to work with Git in the context of Android. The repo command is an executable Python script that you can put anywhere in your path. In working with the Android source files, you use Repo for across-network operations. For example, with a single Repo working directory.

In most situations, you can use Git instead of Repo, or mix Repo and Git commands to form complex commands. However, using Repo for basic across-network operations makes your work much simpler. For more details on Repo, see the Repo Command Reference and Repo README.

https://source.android.com/setup/develop/repo

Homepage: https://gerrit.googlesource.com/git-repo/
Bug reports: https://bugs.chromium.org/p/gerrit/issues/list?q=component:repo
Source: https://gerrit.googlesource.com/git-repo/



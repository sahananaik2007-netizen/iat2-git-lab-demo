# iat2-git-lab-demo
"## Updated remotely by teammate"

sahananaik@asusvivobook MINGW64 ~
$ git --version
git version 2.55.0.windows.5

sahananaik@asusvivobook MINGW64 ~
$ git config --global user.name "sahana nayak"

sahananaik@asusvivobook MINGW64 ~
$ git config --global user.email "sahananaik2007@gmail.com"

sahananaik@asusvivobook MINGW64 ~
$ git config --list
diff.astextplain.textconv=astextplain
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.process=git-lfs filter-process
filter.lfs.required=true
http.sslbackend=schannel
core.autocrlf=true
core.fscache=true
core.symlinks=false
pull.rebase=false
credential.helper=manager
credential.https://dev.azure.com.usehttppath=true
init.defaultbranch=master
user.name=sahana nayak
user.email=sahananaik2007@gmail.com
use.name=sahana nayak

sahananaik@asusvivobook MINGW64 ~
$ mkdir iat2-git-lab-demo

sahananaik@asusvivobook MINGW64 ~
$ cd iat2-git-lab-demo

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo
$ git init
Initialized empty Git repository in C:/Users/sahananaik/iat2-git-lab-demo/.git/

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo (master)
$ git status
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo (master)
$ ls -la
total 32
drwxr-xr-x 1 sahananaik 197121 0 Dec  3 20:39 ./
drwxr-xr-x 1 sahananaik 197121 0 Dec  3 20:39 ../
drwxr-xr-x 1 sahananaik 197121 0 Dec  3 20:39 .git/

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo (master)
$ cd..
bash: cd..: command not found

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo (master)
$ git clone https://github.com/sahananaik2007-netizen/iat2-git-lab-demo.git iat2-git-lab-demo-clone
Cloning into 'iat2-git-lab-demo-clone'...
warning: You appear to have cloned an empty repository.

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo (master)
$ cd iat2-git-lab-demo-clone

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git remote -v
origin  https://github.com/sahananaik2007-netizen/iat2-git-lab-demo.git (fetch)
origin  https://github.com/sahananaik2007-netizen/iat2-git-lab-demo.git (push)

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git branch -a

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git log --oneline
fatal: your current branch 'main' does not have any commits yet

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$  ^C

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git add hello.py
fatal: pathspec 'hello.py' did not match any files

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git branch -a

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git log --oneline
fatal: your current branch 'main' does not have any commits yet

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git switch main]
fatal: invalid reference: main]

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git switch main
fatal: invalid reference: main

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ echo "Local change" >> hello.py

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git add hello.py
warning: in the working copy of 'hello.py', LF will be replaced by CRLF the next time Git touches it

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git commit -m "Local change before rebase"
[main (root-commit) 62603a8] Local change before rebase
 1 file changed, 1 insertion(+)
 create mode 100644 hello.py

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git fetch origin
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 909 bytes | 43.00 KiB/s, done.
From https://github.com/sahananaik2007-netizen/iat2-git-lab-demo
 * [new branch]      main       -> origin/main

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git log --oneline main
62603a8 (HEAD -> main) Local change before rebase

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git log --oneline origin/main
b37ac8c (origin/main, origin/HEAD) Add update note to README

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git rebase origin/main
Successfully rebased and updated refs/heads/main.

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git log --oneline --graph
* 289e68f (HEAD -> main) Local change before rebase
* b37ac8c (origin/main, origin/HEAD) Add update note to README

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git push origin/main
fatal: 'origin/main' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git push origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 309 bytes | 103.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/sahananaik2007-netizen/iat2-git-lab-demo.git
   b37ac8c..289e68f  main -> main

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ echo "Version:Intial">version.txt

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git add version.txt
warning: in the working copy of 'version.txt', LF will be replaced by CRLF the next time Git touches it

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git commit -m "Set Version to A on branch-a"
[main e828bd1] Set Version to A on branch-a
 1 file changed, 1 insertion(+)
 create mode 100644 version.txt

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git switch main
Already on 'main'
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git switch -c branch-a
Switched to a new branch 'branch-a'

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (branch-a)
$ echo "Version:A" > version.txt

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (branch-a)
$ git add version.txt
warning: in the working copy of 'version.txt', LF will be replaced by CRLF the next time Git touches it

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (branch-a)
$ git commit -m "Set Version to A on branch-b"
[branch-a 6fff86a] Set Version to A on branch-b
 1 file changed, 1 insertion(+), 1 deletion(-)

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (branch-a)
$ git switch main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git switch -c branch-b
Switched to a new branch 'branch-b'

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (branch-b)
$ echo "Version:B" > version.txt

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (branch-b)
$ git add version.txt
warning: in the working copy of 'version.txt', LF will be replaced by CRLF the next time Git touches it

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (branch-b)
$ git commit -m "Set version to B on branch-b"
[branch-b 4db8c57] Set version to B on branch-b
 1 file changed, 1 insertion(+), 1 deletion(-)

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (branch-b)
$ git switch main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git merge branch-a
Updating e828bd1..6fff86a
Fast-forward
 version.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git merge branch-b
Auto-merging version.txt
CONFLICT (content): Merge conflict in version.txt
Automatic merge failed; fix conflicts and then commit the result.

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main|MERGING)
$ git status
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   version.txt

no changes added to commit (use "git add" and/or "git commit -a")

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main|MERGING)
$ cat version.txt
<<<<<<< HEAD
Version:A
=======
Version:B
>>>>>>> branch-b

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main|MERGING)
$ echo "Version:A+B merged" > version.txt

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main|MERGING)
$ git add version.txt
warning: in the working copy of 'version.txt', LF will be replaced by CRLF the next time Git touches it

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main|MERGING)
$ git commit -m "Resolve merge conflict in version.txt"
[main a86e4bc] Resolve merge conflict in version.txt

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git log --oneline --grapg --all
fatal: unrecognized argument: --grapg

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git log --oneline --graph --all
*   a86e4bc (HEAD -> main) Resolve merge conflict in version.txt
|\
| * 4db8c57 (branch-b) Set version to B on branch-b
* | 6fff86a (branch-a) Set Version to A on branch-b
|/
* e828bd1 Set Version to A on branch-a
* 289e68f (origin/main, origin/HEAD) Local change before rebase
* b37ac8c Add update note to README

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git status
On branch main
Your branch is ahead of 'origin/main' by 4 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git log --oneline
a86e4bc (HEAD -> main) Resolve merge conflict in version.txt
4db8c57 (branch-b) Set version to B on branch-b
6fff86a (branch-a) Set Version to A on branch-b
e828bd1 Set Version to A on branch-a
289e68f (origin/main, origin/HEAD) Local change before rebase
b37ac8c Add update note to README

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git tag v1.0

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git tag
v1.0

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git show v1.0
commit a86e4bcf6423b089e1348ad606a43c93be94b2df (HEAD -> main, tag: v1.0)
Merge: 6fff86a 4db8c57
Author: sahana nayak <sahananaik2007@gmail.com>
Date:   Thu Dec 3 21:13:32 2026 +0530

    Resolve merge conflict in version.txt

diff --cc version.txt
index afe3f4b,ca0584b..d7a0039
--- a/version.txt
+++ b/version.txt
@@@ -1,1 -1,1 +1,1 @@@
- Version:A
 -Version:B
++Version:A+B merged

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)
$ git push origin v1.0
Enumerating objects: 13, done.
Counting objects: 100% (13/13), done.
Delta compression using up to 8 threads
Compressing objects: 100% (8/8), done.
Writing objects: 100% (12/12), 1006 bytes | 100.00 KiB/s, done.
Total 12 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), done.
To https://github.com/sahananaik2007-netizen/iat2-git-lab-demo.git
 * [new tag]         v1.0 -> v1.0

sahananaik@asusvivobook MINGW64 ~/iat2-git-lab-demo/iat2-git-lab-demo-clone (main)

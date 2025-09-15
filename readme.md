Last login: Mon Sep 15 06:32:08 on ttys000
jayslaptop@Jays-MacBook-Pro ~ % mkdir readme.md
mkdir: readme.md: File exists
jayslaptop@Jays-MacBook-Pro ~ % cd readme.md
jayslaptop@Jays-MacBook-Pro readme.md % git init
Reinitialized existing Git repository in /Users/jayslaptop/readme.md/.git/
jayslaptop@Jays-MacBook-Pro readme.md % vi readme.md
jayslaptop@Jays-MacBook-Pro readme.md % git branch -b ls
error: unknown switch `b'
usage: git branch [<options>] [-r | -a] [--merged] [--no-merged]
   or: git branch [<options>] [-f] [--recurse-submodules] <branch-name> [<start-point>]
   or: git branch [<options>] [-l] [<pattern>...]
   or: git branch [<options>] [-r] (-d | -D) <branch-name>...
   or: git branch [<options>] (-m | -M) [<old-branch>] <new-branch>
   or: git branch [<options>] (-c | -C) [<old-branch>] <new-branch>
   or: git branch [<options>] [-r | -a] [--points-at]
   or: git branch [<options>] [-r | -a] [--format]

Generic options
    -v, --[no-]verbose    show hash and subject, give twice for upstream branch
    -q, --[no-]quiet      suppress informational messages
    -t, --[no-]track[=(direct|inherit)]
                          set branch tracking configuration
    -u, --[no-]set-upstream-to <upstream>
                          change the upstream info
    --[no-]unset-upstream unset the upstream info
    --[no-]color[=<when>] use colored output
    -r, --remotes         act on remote-tracking branches
    --contains <commit>   print only branches that contain the commit
    --no-contains <commit>
                          print only branches that don't contain the commit
    --[no-]abbrev[=<n>]   use <n> digits to display object names

Specific git-branch actions:
    -a, --all             list both remote-tracking and local branches
    -d, --[no-]delete     delete fully merged branch
    -D                    delete branch (even if not merged)
    -m, --[no-]move       move/rename a branch and its reflog
    -M                    move/rename a branch, even if target exists
    --[no-]omit-empty     do not output a newline after empty formatted refs
    -c, --[no-]copy       copy a branch and its reflog
    -C                    copy a branch, even if target exists
    -l, --[no-]list       list branch names
    --[no-]show-current   show current branch name
    --[no-]create-reflog  create the branch's reflog
    --[no-]edit-description
                          edit the description for the branch
    -f, --[no-]force      force creation, move/rename, deletion
    --merged <commit>     print only branches that are merged
    --no-merged <commit>  print only branches that are not merged
    --[no-]column[=<style>]
                          list branches in columns
    --[no-]sort <key>     field name to sort on
    --[no-]points-at <object>
                          print only branches of the object
    -i, --[no-]ignore-case
                          sorting and filtering are case insensitive
    --[no-]recurse-submodules
                          recurse through submodules
    --[no-]format <format>
                          format to use for the output

jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b ls
Switched to a new branch 'ls'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b cd
Switched to a new branch 'cd'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b mkdir
Switched to a new branch 'mkdir'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b rm
Switched to a new branch 'rm'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b mv
Switched to a new branch 'mv'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b chmod
Switched to a new branch 'chmod'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b pwd
Switched to a new branch 'pwd'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b git init
fatal: 'init' is not a commit and a branch 'git' cannot be created from it
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b git add
fatal: 'add' is not a commit and a branch 'git' cannot be created from it
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b git_init
Switched to a new branch 'git_init'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b git_branch
Switched to a new branch 'git_branch'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b git_add
Switched to a new branch 'git_add'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b git_checkout
Switched to a new branch 'git_checkout'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout -b git_merge
Switched to a new branch 'git_merge'
jayslaptop@Jays-MacBook-Pro readme.md % git branch
jayslaptop@Jays-MacBook-Pro readme.md % git branch rm
fatal: not a valid object name: 'git_merge'
jayslaptop@Jays-MacBook-Pro readme.md % git checkout main
error: pathspec 'main' did not match any file(s) known to git
jayslaptop@Jays-MacBook-Pro readme.md % git checkout ls
error: pathspec 'ls' did not match any file(s) known to git
jayslaptop@Jays-MacBook-Pro readme.md % ssh-keygen
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/jayslaptop/.ssh/id_ed25519): readme.md
readme.md already exists.
Overwrite (y/n)? y
Enter passphrase for "readme.md" (empty for no passphrase): 
Enter same passphrase again: 
Saving key "readme.md" failed: Is a directory
jayslaptop@Jays-MacBook-Pro readme.md % vi id_rsa.pub
jayslaptop@Jays-MacBook-Pro readme.md % cd .ssh/
cd: no such file or directory: .ssh/
jayslaptop@Jays-MacBook-Pro readme.md % cd .ssh
cd: no such file or directory: .ssh
jayslaptop@Jays-MacBook-Pro readme.md % ssh-keygen -t rsa -b 2048
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/jayslaptop/.ssh/id_rsa): readme.md
readme.md already exists.
Overwrite (y/n)? y
Enter passphrase for "readme.md" (empty for no passphrase): 
Enter same passphrase again: 
Saving key "readme.md" failed: Is a directory
jayslaptop@Jays-MacBook-Pro readme.md % cd.ssh
zsh: command not found: cd.ssh
jayslaptop@Jays-MacBook-Pro readme.md % cd .ssh
cd: no such file or directory: .ssh
jayslaptop@Jays-MacBook-Pro readme.md % vi id_rsa.pub
jayslaptop@Jays-MacBook-Pro readme.md % ls -al ~/.ssh
total 16
drwx------   4 jayslaptop  staff  128 Sep 15 05:47 .
drwxr-xr-x+ 31 jayslaptop  staff  992 Sep 15 16:43 ..
-rw-------   1 jayslaptop  staff  432 Sep 15 05:47 id_ed25519
-rw-r--r--   1 jayslaptop  staff  115 Sep 15 05:47 id_ed25519.pub
jayslaptop@Jays-MacBook-Pro readme.md % ssh-keygen -t ed25519 -C readme.md
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/jayslaptop/.ssh/id_ed25519): 
/Users/jayslaptop/.ssh/id_ed25519 already exists.
Overwrite (y/n)? y
Enter passphrase for "/Users/jayslaptop/.ssh/id_ed25519" (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /Users/jayslaptop/.ssh/id_ed25519
Your public key has been saved in /Users/jayslaptop/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:7dak2Ct0YYmnJHUkcMI5ctVJsNj17jlTX2QAOlI95kU readme.md
The key's randomart image is:
+--[ED25519 256]--+
|     .o+===o.oE  |
|    . ==.=+o+ .. |
|     o.o+oo+.o  o|
|      . oo=o.  o |
|       oS+..o . .|
|        o+.= o ..|
|       ...= *   .|
|        .. . o   |
|         ..      |
+----[SHA256]-----+
jayslaptop@Jays-MacBook-Pro readme.md % vi id_rsa.pub
jayslaptop@Jays-MacBook-Pro readme.md % cd .ssh
cd: no such file or directory: .ssh
jayslaptop@Jays-MacBook-Pro readme.md % cd .ssh/
cd: no such file or directory: .ssh/
jayslaptop@Jays-MacBook-Pro readme.md % open ~/.ssh/config
The file /Users/jayslaptop/.ssh/config does not exist.
jayslaptop@Jays-MacBook-Pro readme.md % touch ~/.ssh/config
jayslaptop@Jays-MacBook-Pro readme.md % open ~/.ssh/config
jayslaptop@Jays-MacBook-Pro readme.md % open ~/.ssh/config
jayslaptop@Jays-MacBook-Pro readme.md % --apple-use-keychain
zsh: command not found: --apple-use-keychain
jayslaptop@Jays-MacBook-Pro readme.md % pbcopy < ~/.ssh/id_ed25519.pub
jayslaptop@Jays-MacBook-Pro readme.md % ssh-add
Identity added: /Users/jayslaptop/.ssh/id_ed25519 (readme.md)
jayslaptop@Jays-MacBook-Pro readme.md % ls -al ~/.ssh
total 24
drwx------   5 jayslaptop  staff  160 Sep 15 16:51 .
drwxr-xr-x+ 31 jayslaptop  staff  992 Sep 15 16:54 ..
-rw-r--r--@  1 jayslaptop  staff  114 Sep 15 16:51 config
-rw-------   1 jayslaptop  staff  399 Sep 15 16:47 id_ed25519
-rw-r--r--   1 jayslaptop  staff   91 Sep 15 16:47 id_ed25519.pub
jayslaptop@Jays-MacBook-Pro readme.md % ~/.ssh/id_rsa.pub
zsh: no such file or directory: /Users/jayslaptop/.ssh/id_rsa.pub
jayslaptop@Jays-MacBook-Pro readme.md % ~/.ssh/id_ed25519.pub
zsh: permission denied: /Users/jayslaptop/.ssh/id_ed25519.pub
jayslaptop@Jays-MacBook-Pro readme.md % id_rsa.pub
zsh: command not found: id_rsa.pub
jayslaptop@Jays-MacBook-Pro readme.md % ssh/id_rsa.pub
zsh: no such file or directory: ssh/id_rsa.pub
jayslaptop@Jays-MacBook-Pro readme.md % ssh-keygen -t ed25519 -C Jelanimorgandesign@gmail.com
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/jayslaptop/.ssh/id_ed25519): 
/Users/jayslaptop/.ssh/id_ed25519 already exists.
Overwrite (y/n)? y
Enter passphrase for "/Users/jayslaptop/.ssh/id_ed25519" (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /Users/jayslaptop/.ssh/id_ed25519
Your public key has been saved in /Users/jayslaptop/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:l4Vnn2Ee4GMGSdOYxaf0en3gvJO4AgpuMMDKxo/Mwd0 Jelanimorgandesign@gmail.com
The key's randomart image is:
+--[ED25519 256]--+
|         .+Bo    |
|          +=+..  |
|.         ..O++  |
|..         B.=o+ |
|=.. .   S o  ++o |
|.*o..E  ..  . + o|
|+ ++ . . .   o o.|
| + .o .   . . +  |
|   .       ... . |
+----[SHA256]-----+
jayslaptop@Jays-MacBook-Pro readme.md % ssh-add --apple-use-keychain ~/.ssh/id_ed25519       
Identity added: /Users/jayslaptop/.ssh/id_ed25519 (Jelanimorgandesign@gmail.com)
jayslaptop@Jays-MacBook-Pro readme.md % pbcopy < ~/.ssh/id_ed25519.pub
jayslaptop@Jays-MacBook-Pro readme.md % git status
On branch git_merge

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	id_rsa.pub

nothing added to commit but untracked files present (use "git add" to track)
jayslaptop@Jays-MacBook-Pro readme.md % git add readme.md
jayslaptop@Jays-MacBook-Pro readme.md % git commit -m 
error: switch `m' requires a value
jayslaptop@Jays-MacBook-Pro readme.md % git commit -m 'Added ReadMe'
On branch git_merge

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	id_rsa.pub

nothing added to commit but untracked files present (use "git add" to track)
jayslaptop@Jays-MacBook-Pro readme.md % git push readme.md main  
error: src refspec main does not match any
error: failed to push some refs to 'readme.md'
jayslaptop@Jays-MacBook-Pro readme.md % git push readme.md 
fatal: The current branch git_merge has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream readme.md git_merge

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.

jayslaptop@Jays-MacBook-Pro readme.md % git push --set-upstream readme.md git_merge
error: src refspec git_merge does not match any
error: failed to push some refs to 'readme.md'
jayslaptop@Jays-MacBook-Pro readme.md % git_merge
zsh: command not found: git_merge
jayslaptop@Jays-MacBook-Pro readme.md % git merge
fatal: No remote for the current branch.
jayslaptop@Jays-MacBook-Pro readme.md % git remote add origin https://github.com/jelanimorgandesign/Linux-and-GIT-Command-Cheat-Sheet.git
git branch -M main
git push -u origin main
error: src refspec main does not match any
error: failed to push some refs to 'https://github.com/jelanimorgandesign/Linux-and-GIT-Command-Cheat-Sheet.git'
jayslaptop@Jays-MacBook-Pro readme.md % git remote add readme.md git@github.com:jelanimorgandesign/Linux-and-GIT-Command-Cheat-Sheet.git
jayslaptop@Jays-MacBook-Pro readme.md % git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	id_rsa.pub

nothing added to commit but untracked files present (use "git add" to track)
jayslaptop@Jays-MacBook-Pro readme.md % git push readme.md main
error: src refspec main does not match any
error: failed to push some refs to 'github.com:jelanimorgandesign/Linux-and-GIT-Command-Cheat-Sheet.git'
jayslaptop@Jays-MacBook-Pro readme.md % git push readme.md
error: src refspec refs/heads/main does not match any
error: failed to push some refs to 'github.com:jelanimorgandesign/Linux-and-GIT-Command-Cheat-Sheet.git'
jayslaptop@Jays-MacBook-Pro readme.md % git push origin main
error: src refspec main does not match any
error: failed to push some refs to 'https://github.com/jelanimorgandesign/Linux-and-GIT-Command-Cheat-Sheet.git'
jayslaptop@Jays-MacBook-Pro readme.md % 

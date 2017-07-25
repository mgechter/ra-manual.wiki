1. Download the snapshot tar.gz file from http://repo.or.cz/git-gui.git/commit/ccc985126f23ff5d9ac610cb820bca48405ff5ef to `~/work/download`. Go to the url, and click "tar.gz"
[[https://github.com/mgechter/ra-manual/blob/master/snapshot_git-gui.png]]
2. `tar xzf ~/work/download/git-gui-ccc9851.tar.gz`
3. Edit `~/work/download/git-gui-ccc9851/git-gui.sh`. **IN VIM:** You can do this by typing `vim ~/work/download/git-gui-ccc9851/git-gui.sh`.
4. Change line 897 from `set default_config(gui.usettk) 1` to `set default_config(gui.usettk) [expr {[package vcompare [info patchlevel] 8.6b2] >= 0}]` and save. **IN VIM:** type `i` then do the changes. To save and quite type `ESC`, and then `:wq`.
5. You can now use git-gui.sh to make commits in the slums-india repository. However, you will still need to enter `git push` from the command line to push.
6. If you want to compile git-gui, you should execute a command like

```
make install DESTDIR=/storage/work/mdg5396/local_software/ sharedir=/storage/work/mdg5396/local_software/usr/share/
```

with your PSU name instead of mdg5396. You make need to issue the command `make` from your git-gui download directory for this to work.

Finally, to load the GUI type `./git-gui.sh`.

Common troubleshoots (MAC)
---------------------------
- If you lose connection due to a _broken pipe_, one simple fix would be to create a local ssh config file for your user profile on your Mac.  Simply create a file called config in the same directory as your ssh known_hosts file (e.g. /Users/<username>/.ssh/config) and add the following to it:
```
 Host aci-b.aci.ics.psu.edu
           ServerAliveInterval 60
```
 

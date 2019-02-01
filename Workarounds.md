# Workarounds while waiting for the Git Extensions SVN plugin

## 1. Configure scripts in Git Extensions

Go to `Repository` > `Repository settings` and open the section `Git Extensions` > `Scripts`. There you can add 3 scripts like this:
![svn_scripts1](https://user-images.githubusercontent.com/46861028/52126814-aa5cb980-2630-11e9-8ecf-1ddbb7045086.png)

1. **Name:** You can pick any name you like, p.e. `SVN Fetch`, `SVN Rebase` and `SVN DCommit`.
2. **Command:** `git` for all 3 cases.
3. **Arguments:** `svn fetch`, `svn rebase` and `svn dcommit`, respectively.
4. **On event:** Ok, `ShowInUserMenubar` is not really an event. But it will make the scripts accessible from the menu bar. 
5. **Add to revision grid context menu:** Check this to have the scripts accessible from the context menu (right clicking on revision graph).
6. **Icon:** Optional. Pick the icons you like, p.e. `PullFetch`, `PullRebase` and `Push`.

Now you will see this:
![svn_scripts2](https://user-images.githubusercontent.com/46861028/52126815-aa5cb980-2630-11e9-995a-f8e49895e82b.png)

## 2. Use the console
You can use either Git Extensions' integrated console or the normal Windows command line, both work the same way.

For `SVN Fetch`, `SVN Rebase` and `SVN DCommit`, respectively type:
```
git svn fetch
git svn rebase
git svn dcommit
```
_Note:_ The revision graph is not automatically refreshed after these commands. You need to do it manually.

For `SVN Clone` type:
```
cd C:\local\dir
git svn clone --stdlayout http://example.com/svn/repository local_repo
```
These commands correspond to the old Git Extensions dialog.
![SVN clone dialog](https://user-images.githubusercontent.com/46861028/52055310-546c1100-255f-11e9-9647-08f13c8f213f.png)
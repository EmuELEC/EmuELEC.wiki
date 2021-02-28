## Unless you know how to troubleshoot, I recommend that you do not compile the "master" branch as it will be frozen to the current stable version, and some errors might arise (like 404s from external repositories). Use the "dev" branch instead

If you want to contribute with a PR but are new to GitHub, follow these instructions courtesy of http://github.com/Kegg1701

## Also note, please use the [dev](https://github.com/EmuELEC/EmuELEC/tree/dev) branch for PRs


## **Git fork -- Update from upstream and 'push' your changes..**

_**after creating fork from with github web interface head to your build environment...**_

_**Open your terminal of choice in the directory and start with...**_

```
git clone https://github.com/YOUR-USERNAME/EmuELEC.git
cd EmuELEC
git checkout dev
```
================================================================

_**now check your remotes and upstream from original repo**_

`git remote -v`

_**if upstream is missing add it -- one time operation**_

`git remote add upstream https://github.com/EmuELEC/EmuELEC.git`

================================================================

_**update from upstream**_

```
git fetch upstream
git merge upstream/dev
```

_**sync upstream merge back to your fork on git**_

`git push origin dev`

================================================================

_**after making changes push them to your fork**_

_making sure back at your EmuELEC/_

```
git add .
git commit . -m "short description"
git push origin dev
```

================================================================

**head back to your fork on github and submit a Pull Request...**

_** the notes are more for linux users_ but can be adapted to any git client
If you want to contribute with a PR but are new to GitHub, follow these instructions courtesy of http://github.com/Kegg1701

## **Git fork -- Update from upstream and 'push' your changes..**

_**after creating fork from with github web interface head to your build enviroment...**_

_**Open your terminal of choice in the directory and start with...**_

git clone https://github.com/YOUR-USERNAME/EmuELEC.git

cd EmuELEC

================================================================

_**now check your remotes and upstream from original repo**_

git remote -v

_**if upstream is missing add it -- one time operation**_

git remote add upstream https://github.com/EmuELEC/EmuELEC.git

================================================================

_**update from upstream**_

git fetch upstream

git merge upstream/master

_**sync upstream merge back to your fork on git**_

git push origin master

================================================================

_**after making changes push them to your fork**_

_making sure back at your EmuELEC/_

git add .

git commit . -m "short description"

git push origin master

================================================================

**head back to your fork on github and submit a Pull Request...**

_** the notes are more for linux users_
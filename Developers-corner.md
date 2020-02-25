If you want to contribute with a PR but are new to GitHub, follow these instructions courtesy of http://github.com/Kegg1701

```
Git fork -- Update from upstream and 'push' your changes.. 

##-- after creating fork from with github web interface... --##

git clone https://github.com/YOUR-USERNAME/EmuELEC.git

##-- now check your remotes and upstream from original repo --##

git remote -v
git remote add upstream https://github.com/EmuELEC/EmuELEC.git

##-- update from upstream --##

git fetch upstream
git merge upstream/master

##-- sync upstream merge back to your fork on git --##

git push origin master

===========================================================

##-- Making and push your changes --##

git add .

git commit . "short description"

git push origin master

===========================================================

head back to your fork on github and submit a Pull Request..
```
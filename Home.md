Phantom Wind
============

Basic git instructions
----------------------

```
local commit 

 git status
 git diff src/main/eos.F90
 git add filename
 git commit -m "these are all the changes I made made"
 git push

getting a specific revision
 git checkout 536aa21 -b Krome

undo last commit while keeping the changes
 git reset --soft HEAD~1

getting updates:
 git stash
 git pull
 git stash pop

set OMP THREAD number
  export OMP_NUM_THREADS=1
```

Merge official PHANTOM branch with master
-----------------------------------------
```
 git checkout master
 git pull
 git fetch upstream
 git merge upstream/master
```

Merge local master into wind branch
-----------------------------------
```
 git checkout master
 git pull
 git checkout wind
 git merge master
```

Ignore devel directory when merging wind with master
----------------------------------------------------
```
Working solution : prevent the automatic commit of the merge and then remove devel before commiting
 git checkout master
 git merge --no-commit --no-ff wind
 git reset -- devel
 git commit


The solution with .gitattribues does not work for me ?
 _git config --global merge.ours.driver true_
 _git checkout master_
 _echo "devel merge=ours" >> .gitattributes_
 _git merge --no-commit --no-ff wind_
```

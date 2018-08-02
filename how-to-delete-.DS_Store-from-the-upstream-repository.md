<From upstream>
0. cd "project local directory"
1. git rm -r —cached .DS_Store
2. git commit -m "remove .DS_Store"
3. git push upstream "branch name of upstream where you want to pull(e.g. master)"


<From origin>
0. cd "project local directory"
1. git rm -r —cached .DS_Store
2. git commit -m "remove .DS_Store"
3. git push origin "branch name of upstream where you want to pull(e.g. master)"



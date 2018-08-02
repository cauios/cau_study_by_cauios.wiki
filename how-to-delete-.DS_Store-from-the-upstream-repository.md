<From upstream>
1. cd "project local directory"
2. git rm -r —cached .DS_Store
3. git commit -m "remove .DS_Store"
4. git push upstream "branch name of upstream where you want to pull(e.g. master)"


<From origin>
1. cd "project local directory"
2. git rm -r —cached .DS_Store
3. git commit -m "remove .DS_Store"
4. git push origin "branch name of upstream where you want to pull(e.g. master)"



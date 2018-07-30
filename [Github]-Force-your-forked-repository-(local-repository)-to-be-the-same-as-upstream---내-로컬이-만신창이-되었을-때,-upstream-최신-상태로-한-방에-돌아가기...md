Written on 05/05/2018

The origin of the information: 
1. Force your forked repository (local repository) to be the same as upstream: https://gist.github.com/glennblock/1974465
2. Git HowTo: revert a commit already pushed to a remote repository: http://christoph.ruegg.name/blog/git-howto-revert-a-commit-already-pushed-to-a-remote-reposit.html
3. How to permanently remove few commits from remote branch
: https://stackoverflow.com/questions/3293531/how-to-permanently-remove-few-commits-from-remote-branch


<Case1 - When you haven't pushed what you screwed up in your local repo!(local repo에서 망친 내용 아직 origin remote repo로 push하지 않았을 때)>
*Note that* Use this, only when you can discard all the changes in your local working directory you have made after the latest version of the upstream. This is because the commands below will remove all new changes in your local working directory.

1. $ cd 'your local repository directory'
2. $ git fetch upstream
3. $ git reset --hard upstream/master
* be careful, this will delete all your changes on your forked master
4. $ git push --force



<When you have pushed what you screwed up in your local repo!(local repo에서 망친 내용이 이미 origin remote repo로 push 되었을 때)>
*Note that* Use this, only when you can discard all the changes in your local working directory you have made after the latest version of the upstream. This is because the commands below will remove all new changes in your local working directory.

1. $ cd 'your local repository directory'
2. $ git checkout <name of branch(or master) where you pushed the wrong implementations>
3. $ git reflog
* you will see a list of every thing you've done in git, across all branches!
* each one has an index HEAD@{index}
* find the one before you broke everything
4. q
* type q to go out from the reflog status
5. $ git reset HEAD@{index}
* type inside{} the index number you have found the former step
6. go to the my origin remote repo, and then check if the commits I wanted to delete are removed from that branch
7. $ git push --force
8. if you don't need the branch anymore, just delete the branch from your origin remote repo
9. $ git checkout master
10. $ git fetch upstream
11. $ git reset --hard upstream/master
* be careful, this will delete all your changes on your forked master
12. $ git push --force 

13. $ cd 'your local repository directory'
14. $ git fetch upstream
15. $ git reset --hard upstream/master
* be careful, this will delete all your changes on your forked master
16. $ git push --force


Additional References
1. git checkout
The git checkout command lets you navigate between the branches created by git branch. Checking out a branch updates the files in the working directory to match the version stored in that branch, and it tells Git to record all new commits on that branch. Think of it as a way to select which line of development you’re working on. (https://www.atlassian.com/git/tutorials/using-branches/git-checkout)

2. git reset
(https://git-scm.com/book/ko/v2/Git-%EB%8F%84%EA%B5%AC-Reset-%EB%AA%85%ED%99%95%ED%9E%88-%EC%95%8C%EA%B3%A0-%EA%B0%80%EA%B8%B0)
(http://ohshitgit.com/)

3. HEAD
HEAD는 현재 브랜치를 가리키는 포인터이며, 브랜치는 브랜치에 담긴 커밋 중 가장 마지막 커밋을 가리킨다. 지금의 HEAD가 가리키는 커밋은 바로 다음 커밋의 부모가 된다. 단순하게 생각하면 HEAD는 마지막 커밋의 스냅샷이다.(https://git-scm.com/book/ko/v2/Git-%EB%8F%84%EA%B5%AC-Reset-%EB%AA%85%ED%99%95%ED%9E%88-%EC%95%8C%EA%B3%A0-%EA%B0%80%EA%B8%B0)
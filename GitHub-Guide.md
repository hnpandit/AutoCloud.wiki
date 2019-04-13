Step 1: Start with git status and make sure you are not working with any other branch.

Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean

Step 2: Pull latest code.

Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git pull
Already up to date.

Step 3: Create new branch (initial)

Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git checkout -b hp
Switched to a new branch 'hp'

Step 4: Make code changes

When you are ready to check in and merge your changes….

Step 5: Make code changes

When you are ready to check in and merge your changes….

Step 6: Do git status and verify your changes

Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git status
On branch hp
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   server.js

no changes added to commit (use "git add" and/or "git commit -a")

Step 7: Add your changes to your local branch

Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git add .
Himanshus-MacBook-Pro:AutoCloud himanshupandit$ 

Step 8: Commit your changes

Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git commit -m "changed server.js port back to 3001"
[hp 9c7239e] changed server.js port back to 3001
 1 file changed, 1 insertion(+), 1 deletion(-)

Step 9: Push your changes

Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git push origin hp
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 310 bytes | 310.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
remote: 
remote: Create a pull request for 'hp' on GitHub by visiting:
remote:      https://github.com/hnpandit/AutoCloud/pull/new/hp
remote: 
To https://github.com/hnpandit/AutoCloud.git
 * [new branch]      hp -> hp

Now you have your changes in your github in your branch. Now, you will work with your browser.

Step 10: Go to your repository. 


https://github.com/hnpandit/AutoCloud



Step 11: Create a new pull request from your branch, merge your changes with master after review (no conflicts) and then delete your branch.

1.	Go to Code and Branches and locate your branch.
2.	Create new pull request.
3.	Follow steps and make sure there are no conflicts.
4.	Go back to Code/Branches and delete this branch.

Now you go back to your local git.

Step 12: Delete your local branch.

Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git status
On branch hp
nothing to commit, working tree clean
Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git checkout master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git branch -D hp
Deleted branch hp (was 9c7239e).
Himanshus-MacBook-Pro:AutoCloud himanshupandit$ git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean




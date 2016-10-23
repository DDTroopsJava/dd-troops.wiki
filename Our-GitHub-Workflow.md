# Github Workflow - Internal

Very simplified version - non fork (you can use fork, instead of branch)

### Informations:
* Everybody will create it's own branch: ``git checkout -b my_branch``
* Nobody will push directly to master - **NOBODY!**
* Everybody creates new pull request and wait until it's approverd. (Best by Wermington)
* Pull request will be after aprove: **LGTM** Comment, merged to master.
* Every pull request should contains only one commit (2 Maximum)
* For each functionality you should create specific pull request. (User, Troop ...) - To keep better track.
* Use rebase on pull -- no more a lot's of merge commits.
* Everybody has to update it's branch after new master (need to resolve conflicts)
* Each pull request have to pass travis build.
* If there are some functionality, that is not implemented (Example: Unit Tests are testing something that is not implemented yet), comment out that tests.
* If that functionality has been implemented - remove comments and try to run them.
* All the flow and task that has to be done will be in [ISSUES](https://github.com/DDTroopsJava/dd-troops/issues).
* If something is not working create a new issue and assign it to that person who is responsible for that part or just create it and somebody will take it.
* It is on everybody how much issues they will resolve - but keep in mind, that at the end - everybody should have done same amount of work.

---

### Update repository:
* ``git pull --rebase origin master`` -- Updates your branch to branch master
* ``git commit -as `` - Creates commit and sign's it. It is better to use Linux kernel messages format (not required)
* ``git push origin my_branch`` -- updates your branch a can create pull request
* ``git rebase -i HEAD~NUMBER`` -- this is interactive squash -- you can modify and edit commits
* ``git push --force origin my_branch`` -- Use with extra caution. Will forcefully rewrite your branch (required after squash - I have no intention to explain why - learn something about how git works and what is commit and it's hash)
* ``git checkout branch_name`` -- You can switch between branches.


---

### Workflow for **fork**.
* You will fork original repository.
* Clone your fork: ``git clone github.com/user/my_fork.git``
* Add new remote **upstream**: ``git remote add upstream htihub.com/DDTroopsJava/dd-troops.git``
* For pull from main repository: ``git pull --rebase upstream master``
* For push to your repository: ``git push origin master``
* Other things are the same as above, but you have to keep in mind what are you doing and also which remote you wanna use.

---

### Setup Travis build (Optional for fork) :
* go to: [Travis-ci](https://travis-ci.org/)
* Register via github account.
* See instructions there - they are IMHO clear.
* We already have created ``.travis.yml`` for java project with oraclesdk8

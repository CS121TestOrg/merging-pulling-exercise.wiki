# Scenario 1: When you have write access to origin 
You make changes to a file. In the meantime, the origin repo has been updated with the lines that conflict with your changes. In this case, you cannot push the change to origin. The following errors would be thrown on you.

## `[rejected]` error after `git push` 

$ git push  
To https://github.com/jehogit/merging-pulling-exercise.git  
 ! [rejected]        master -> master (fetch first)  
error: failed to push some refs to 'https://github.com/jehogit/merging-pulling-exercise.git'  
hint: Updates were rejected because the remote contains work that you do  
hint: not have locally. This is usually caused by another repository pushing  
hint: to the same ref. You may want to first integrate the remote changes  
hint: (e.g., 'git pull ...') before pushing again.  
hint: See the 'Note about fast-forwards' in 'git push --help' for details.  

Now you have only one option. The conflict should be resolved before you push it to the upstream repo again. You have to pull in the updated file. 

## `CONFLICT` error after `git pull`
Git will try to merge the changes. If there's a conflict, git will mark the lines and throw the following error:

$ git pull  
Auto-merging rainbow.md  
CONFLICT (content): Merge conflict in rainbow.md  
Automatic merge failed; fix conflicts and then commit the result.  

Now open the file, rainbow.md, and see the marks showing the lines conflicting

`# Colors of 121`  

`## RED`  
`<<<<<<< HEAD`  
`Jeho Park`  
`=======`  
`@jehopark`  
`>>>>>>> 037e1f4a702bc2b9027310f1a44f263c9955d998`  

`## ORANGE`  

`## YELLOW`  

`## GREEN`  

`## BLUE`  

`## VIOLET`  

`## Other`  

You can resolve the conflict and try pushing it again. The line before ====== is your line that is conflicting with the line below ======. Resolve the conflict. Now save, add, commit, and push it again. It should all be fine now.

# Scenario 2: When you do not have write access

This is the CS70 case. Instructor has a upstream repo with write access only to the instructor and maintainers. Students fork the repo and clone it to their local computer. They work on their cloned repo (local) and push the changes to the forked repo (remote). After they pushed the changes to the forked repo, they can create a pull request to the instructor's (upstream) repo to make their changes to be added to the upstream repo. 

## When the upstream has been updated and it conflicts with the student's version

The pull request on GitHub will tell you that there's a conflict but you can still request. At this point, you can either resolve the conflict(s) by yourself or let the instructor and maintainers review the conflict and give you feedback via issue.

### Resolve the conflict by yourself

Pull in first and resolve the conflict(s) on your own

(1) Sync your forked repo to catch up all the changes the upstream repo has had; see https://help.github.com/articles/syncing-a-fork/    
(2) Resolve the conflict(s)  
(3) Save, add, and commit
(4) Push to the forked repo  
(5) Create a Pull Request   

### Let the instructor (maintainer) review the conflict

(1) You can still create a Pull Request. This will open an issue on the upstream repo's side. 
(2) Wait for it to be reviewed by the instructor (maintainer).
(3) When the instructor (maintainer) gives you feedback about how to resolve the conflict(s), change your file(s) accordingly.
(4) [Would this change be applied to the current PR so the student doesn't have to do another PR?]

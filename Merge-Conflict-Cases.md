# Scenario 1: When you have write access to origin 
You make a change of a file. In the meantime, the origin repo has been updated with the lines that conflict with your change. In this case, you cannot push the change to origin.

## `[rejected]` error after `git push` 

WL-193-244:merging-exercise jeho$ git push  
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

bash-3.2$ git pull  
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

You can resolve the conflict and try pushing it again.
## After git push 

WL-193-244:merging-exercise jeho$ git push  
To https://github.com/jehogit/merging-pulling-exercise.git  
 ! [rejected]        master -> master (fetch first)  
error: failed to push some refs to 'https://github.com/jehogit/merging-pulling-exercise.git'  
hint: Updates were rejected because the remote contains work that you do  
hint: not have locally. This is usually caused by another repository pushing  
hint: to the same ref. You may want to first integrate the remote changes  
hint: (e.g., 'git pull ...') before pushing again.  
hint: See the 'Note about fast-forwards' in 'git push --help' for details.  

## After pull (another account)

bash-3.2$ git pull  
Auto-merging rainbow.md  
CONFLICT (content): Merge conflict in rainbow.md  
Automatic merge failed; fix conflicts and then commit the result.  

Now open the file, rainbow.md, and see which lines are conflicting, for example, 

`# Colors of 121  `
  
`## RED  `
`<<<<<<< HEAD  `
`Jeho Park  `
`=======  `
`@jehopark  `
`>>>>>>> 037e1f4a702bc2b9027310f1a44f263c9955d998  `
  
`## ORANGE  `
  
`## YELLOW  `

`## GREEN  `

`## BLUE  `

## VIOLET  

## Other  


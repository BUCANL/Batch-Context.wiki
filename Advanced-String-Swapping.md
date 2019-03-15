This page introduces three examples of string swapping use cases that are useful, but have potentially confusing syntax.

# Within a String
 * Config contains: ```fav_color,'red'```  
 * Script has: ```disp(['my favourite color is: ' [fav_color] ]);```  
 * Script generated: ```disp(['my favourite color is: ' 'red'  ]);```
 * Alternate method: ```fav_color,red``` (no quotes around 'red')
 * Script has: ```disp(['my favourite color is: ' '[fav_color]' ]);``` (quotes around '[fav_color]')  
 * Script generated: ```disp(['my favourite color is: ' 'red'  ]);``` 

# Substring Indexing
 * File Name is , ```Subject_1_John_Doe_GoNoGoTask.set```  
 * Script has, ```disp('Saving file: [batch_dfn,.,-1]_sa_purge.set... ]);```  
 * Script generated to run is, ```disp('Saving file: Subject_1_John_Doe_GoNoGoTask_sa_purge.set... ]);``` 

The extra arguments inside the square brackets indicate to:
 * Go to the first period
 * Start from the end moving left (negative one)
 * Remove all of the characters inclusively to the end of the string.

# Multiple Substring Indexing
Using this schema you can make any number of alterations to the strings you are swapping in. This is very helpful for naming jobs. For example, removing the name of the participant from the file name and adding the script name that is executing.

 * File name: ```Subject_1_John_Doe_GoNoGoTask.set```  
 * Script name: ```s01_scalpart.m```
 * Config specifies: ```job_name, [batch_hfn,.,1]_[batch_dfn,_,-3]_[_,4,batch_dfn]```  
 * Middle step:[s01_scalpart ~~.m~~] _  [Subject_1  ~~_John_Doe_GoNoGoTask.set~~]  _  [~~Subject_1_John_Doe_~~ GoNoGoTask.set]  
 * Final result: ```s01_scalpart_Subject_1_GoNoGoTask.set```
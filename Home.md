# Welcome to the CRM wiki!


## CRM Branch structure  

**/master** - Master Git repository which contains the highest level of code. It is usually used to put code into Production. It will be used in a similar fashion as intended.  

**/hotfix** - Maintenance or “hotfix” branches are used to quickly patch production releases.   

**/release** - Release branch encapsulates the source code from the develop branch and will be created based on release schedule. The merge will be done by development team. This is where the ESD Code Review occurs (?).     

**/develop** - Develop branch is used to merge changes from individual developer branches. This merge will be done by the development team. This is where the Internal Code Review occurs.    
      
. **work/Developer1/sprintxx**  {Internal Developer branch used to write code}  
. **work/Developer2/sprintxx**  {Internal Developer branch used to write code}  
. **work/Developer3/sprintxx**  {Internal Developer branch used to write code}    
 

## CRM Solution Structure (Based on Current Solution)  
  
### /release ###  
Autodeployment Tools  
Build   
Import Files  
Reports  
Testing  
PFML.CRM    
PFML.CRM.BatchJobs    
PFML.Integration    
References      
   
### /develop ###
 
PFML.CRM  
PFML.CRM.BatchJobs  
PFML.Integration  
References  

### work/Developerxx/sprintxx ###  

PFML.CRM  
PFML.CRM.BatchJobs  
PFML.Integration  
References



  




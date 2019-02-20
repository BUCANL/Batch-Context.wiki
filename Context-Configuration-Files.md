The batch_context plugin relies on two types of configuration files in order to correctly handle the job batch.
1.  A **Context Config File**
This is a single config text file that specifies local and remote directories and system communication. It is unique to the *user* and the *project*. A user needs to create a new one of these for every project. :so: Name the file to includes the project, user and execution type.

Save your config files as text files, this will make them easy to view, edit and save outside of the batch_context user interface.  
All the configuration files are saved as .cfg and located in the *analysis/support/config* directory.  

You will need a unique context config file for each project. To get started go to:  
 * *File ->Batch-> Context Configuration*
![newbatchclipped](/uploads/97de63b4c08fe414381ae2b6df6222e3/newbatchclipped.png)   

## Editing  
You can create a new or edit an old context config in this user interface. To load an existing config file click on the `| Load Context Config |` button.  You will need to fill out a number of fields depending on whether you will be running the job locally or remotely.  All jobs must fill out the local dependency fields at the top of the block.  
![contextedit](/uploads/936947f6c07f2c7ba518432524a44d4d/contextedit.png)  

A detailed description of each of the fields can be found below:   

*Required for All Jobs:*

**1. Log Path**  
* This is the directory location of your log folder. The log folder is used to collect the intermediate scripts created and used for each file, as well as  collecting any error messages.      

**2. Project Root Directory**  
* Directory location of your project folder. To be set on an individual basis. 

**3. Dependency Root Directory**  
* This is the directory location of your project dependencies. These include EEGLAB and any relevant plugins.

*Only Required for Remote Jobs:*

**4. Username for the Remote Host**  
* Username for your remote host.

**5. Host for Compute Execution**  
* This is the computational system on which jobs will be submitted to the scheduler.

**6. Project Root Archive Address**  
* This is the address to the archive copy of the project folder. This is on a long term storage system that is not used for compute access but rather for backup of persistent files.

**7. Project Root Work Address**  
* This is the address to the working copy of the project folder. This is on a short term storage system that has good performance with compute nodes. 

**8. Dependency Address**  
* This is the address to the path where necessary files (e.g. the EEGLAB file distribution) are located for access by the compute nodes. Typically this folder is included within each project's file distribution but it can also be a central location shared among several projects.

**9. Archive Mount Directory**  
* This is the local path where the remote archive directory can be mounted (e.g. using [sshfs](remote-start-up)). Relative paths are prefixed with [local_project] or the current working directory (pwd) if [Local_project] is empty.

**10. Work Mount Directory**  
*  This is the local path where the remote work directory can be mounted (e.g. using [sshfs](remote-start-up)). Relative paths are prefixed with [local_project] or the current working directory (pwd) if [local_project] is empty.  

**11. Miscellaneous Locations**  
* This field allows the user to add new location names and addresses. The inputs are expected to be key strings and address/paths of other places (e.g. '[external_backup],/media/user/external/backup/project_name]').

*Optional Settings:*

**12. System Variables**
System variables are custom system commands you can quickly make using the other context configuration variables. 

These are strings that will have key strings swapped and then made available for editing before being passed to the "system" command for execution in the system terminal.

## Saving
Once you have filled out all of the fields click on the ***Save As** button to save the file. When running a job in the future, you can simply load this file and it will populate the required fields.

# Batch Configuration Files (*.cfg)
There needs to be a unique batch config file created for each script in the pipeline. Batch config files are not dependent on the project or the user.  
:so: Only create one local and one remote file for each script. To get started go to:  
 * *File -> Batch -> Batch Configuration*  
![newbatchclipped](/uploads/a1b917166c73b03ae7a020e94f789ac9/newbatchclipped.png)

## Editing  
You can create a new or edit and old batch config in this user interface. To load existing batch files click on the `| Get Batch Config File Names |` button.  This interface allows you to look at, and edit, multiple config files at once. This helps you visualize the pipeline order, and ensure that every script you are using has a designated configuration file for it. If you are loading you can adjust the order of the files by changing the names of them in the the load window. If you do not change anything they will be loaded alphabetically. You will need to fill out a number of fields depending on whether you will be running the job locally or remotely.  
![editconfigbuttons](/uploads/15cfea01e62161d13011548c19254ffe/editconfigbuttons.png)

## Batch Config Fields

* Execution Function (exec_func)
  * Specifies the execution function this is generated from a list of installed execution function/scheduler plugins. See [scheduler plugins](scheduler-plugins) for more details.
* Replace String (replace_string)
  * User supplied string-swap variables. Uses the format of [key],value with each set separated by new lines. Some defaults are supplied and can be seen in [builtin string-swaps](builtin-string-swaps)
* Order (order)
  * Specifies the running order of the scripts for each data file. Takes the form of '['a [b ...]']' where a is the current order number, b and any following are the jobs that a is dependent on.
* Session Initialization (session_init)
  * Session Initialization is run once per history file in the submit script. This contains shell code the setups up the environment on the remote for the current job. We use this on the cluster to load modules (programs) and any other environment business.
* Job Name (job_name)
  * Sets the name that is submitted to the scheduler. This can be used for reporting and monitoring
  * This field accepts `[batch_dfn]` and `[batch_hfn]` string swaps
* Job Initialization (job_init)
  * Is inserted before each datafile in a specific submit.sh script. We use this to add LD_RUN_PATH to LD_LIBRARY_PATH before running Amica in this reference pipeline.
* M file name (mfile_name)
  * Used for the Octave/Matlab script file name, also used as the log name. This allows us to make log and mfile names that are a specific as we need.
  * This field accepts `[batch_dfn]` and `[batch_hfn]` string swaps
* Script Prefix / M File Init (m_init)
  * Is run in each m file that batch_context generates, used to setup environment specific settings and imports in Octave/Matlab
* Submit Options / Custom scheduler options (submit_options)
  * Used for generic options to the scheduler, use this if you need to input scheduler or environment specific flags to the scheduler.
* Memory (memory)
  * Computed value of memory allowance for the job. Uses variables `c` and `s`for calculation. The variables `c` and `s` and the whole expression are calculated and assumed to be in 'g' or 'm' based on the last character in the field. 
  * i.e. `100 + 30*c + s*0.01m`
 Note that `s*0.01` is used in typically reversed order to make it more clear that m is unrelated to the expression.
* Time Limit (time_limit)
  * Similar to memory it is a computed value of time allowance. Uses variables `c` and `s` for calculation. The variable `c` and `s` and the whole expression are calculated and assumed to be in 's', 'm' or 'h' based on the last character in the field. 
  i.e. `100 + 30*c + s*0.1m`
* MPI (mpi)
  * Specifies if we need to insert the special flags or strings to use mpi
* Number of tasks (num_tasks)
  * Specifies the number of processes to use, this field does not specify that the processes will be packed onto on machine.
* Threads Per Task (threads_per_task)
  * Specifies the number of threads per task. This will request additional cpus for each task/process.
* Software (software)
  * Specifies if we are using Octave/Matlab or a script. Use Octave to set flags for Octave, leave as none if you want to use another executable file.
* Program Options (program_options)
  * Arbitrary options to pass after the software field, often used for --traditional in Octave, we moved away from --traditional with out reference pipeline and instead added the specific options to the octave.minit due to bugs that exist in the current stable version of octave.

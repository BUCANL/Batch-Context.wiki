Batch configuration files typically have a ***.cfg** extension like the [context configuration](https://github.com/BUCANL/Batch-Context/wiki/Context-Configuration-Files) files. These are the local configurations created for each HTB script. The following section outlines the various fields that an individual configuration can possess.

## Batch Configuration Fields
* Execution Function (exec_func)
  * Specifies the execution driver. See [scheduler information](Scheduler-Information)
* Replace String (replace_string)
  * User defined [String Swaps](Script-Files#string-swap)
* Order (order)
  * Specifies the running order of the scripts for each data file
  * Takes the form of `['a [b ...]']` where `a` is the current order number, `b` and any following are the jobs that `a` is dependent on
* Session Initialization (session_init)
  * Session Initialization is run once per history file in the submit script
  * This contains shell code the sets up the environment on the remote end for the current job
* Job Name (job_name)
  * Sets the name that is submitted to the scheduler
  * This field accepts `[batch_dfn]` and `[batch_hfn]` string swaps
* Job Initialization (job_init)
  * Inserted before each data file in a specific submit.sh script
* M file name (mfile_name)
  * Used for the Octave/Matlab script file name, also used as the log name
  * This field accepts `[batch_dfn]` and `[batch_hfn]` string swaps
* Script Prefix / M File Init (m_init)
  * File reference to prepend all scripts with that set up local script environments
* Submit Options / Custom scheduler options (submit_options)
  * Used if you need to input scheduler or environment specific flags during the submission process
* Memory (memory)
  * Computed value of memory allowance for the job. May use variables `c`, representing the number of channels, and `s`, representing number of samples for calculation. The variables `c` and `s` and the whole expression are calculated and assumed to be in 'g' (gigabytes) or 'm' (megabytes) based on the last character in the field. 
    * i.e. `100 + 30*c + s*0.01m`
  * Note that `s*0.01` is used in typically reversed order to make it more clear that m is unrelated to the expression. 
  * This value may also simply be an absolute value that is not dependent on number of channels and samples.
    * i.e. `8g`
* Time Limit (time_limit)
  * Similar to memory, but it is a computed value of time allowance. Uses variables `c` and `s` for calculation. The variable `c` and `s` and the whole expression are calculated and assumed to be in 's' (seconds), 'm' (minutes) or 'h' (hours) based on the last character in the field. 
    * i.e. `100 + 30*c + s*0.1m` 
  * As in the example for memory allocation, an absolute value may also be used. 
    * i.e. `2h`
* MPI (mpi)
  * Specifies whether to insert the special flags or strings to use mpi
* Number of tasks (num_tasks)
  * Specifies the number of processes to use. This field does not specify that the processes will be packed onto one machine
* Threads Per Task (threads_per_task)
  * Specifies the number of threads per task
* Software (software)
  * Specifies if we are using Octave/Matlab or a script. 
  * Use Octave to set flags for Octave, leave as none if you want to use another executable file
* Program Options (program_options)
  * Arbitrary options to pass after the software field, often used for --traditional in Octave

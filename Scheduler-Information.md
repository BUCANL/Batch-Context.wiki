The way that Batch Context interfaces with the schedulers is through the notion of a driver. The scheduler driver is an extension of the base driver and are loaded from the 
`batch > exec_func` directory. Valid classes override the @ef_base_driver class and are in the form of `@ef_([0-9a-zA-Z])_driver` the name that shows in pop_run_htb is the capture group in the expression. 

Additional drivers can be created by extending the @ef_base_driver and leaving the new class folder in the same directory. It is recommended to copy any of the drivers as a starting point.

# Builtin Schedulers
1. **current_base:** A special driver that does not override the base driver but instead runs the jobs in the current context locally.
2. **sbatch:** [Slurm](https://www.schedmd.com/) implementation.
3. **sqsub:** Qsub is currently a legacy driver, but is still supported.

## Overriding the Base Driver
1. Make a constructor that returns a new object with the base class as the parent.
2. Override the base class format_scheduler method. This is the command line that is run from the submit.sh script. The inputs are consistent with the values passed from submit_line. See the file for the available fields.
3. Override the base class read_jobs method, this should take a string of the command line output from the scheduler and return a list of job ids in a cell array that correspond to the jobs submitted for each data file.
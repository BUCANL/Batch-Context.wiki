The functions used in this extension can be summarised into two categories: **Batch** and **Context**. The **Batch** functions deal with setting up the parameters based on the [Batch Configuration](https://github.com/BUCANL/Batch-Context/wiki/Batch-Configuration-Files) files. The **Context** functions deal with setting up the parameters based on the [Context Configuration](https://github.com/BUCANL/Batch-Context/wiki/Context-Configuration-Files) files. There is also a top-level function, **eegplugin_batch_context()**, that sets up the drop-down GUI menus.

# Batch
* **config_func**  
  * **batchconfig2propgrid.m**  
    * Translate the batch_config structure into a class def object for PropertyGrid GUI editing.
  * **config_parse.m**  
    * Parses the input text by line based on the number of indentation specifies if it is on the root level or the second level into a tree structure.
  * **config_parse_multilevel.m**  
    * Parses the input text by line based on the number of indentation specifies if it is on the root level or any level below that.
  * **init_batch_config.m**  
    * Creates a batch_config classdef object containing the properties that hold parameters for batch executing history template batching scripts. 
  * **propgrid2batchconfig.m**  
    * Translate the class def object for batch_config PropertyGrid GUI editing into a structure. 
  * **text2struct_bc.m**  
    * Read a formated text file into the workspace as a batch_config structure.
 
* **exec_func** 
  * **@ef_base_driver:** This folder contains the base driver functions to set up the scheduler. Some of these functions are meant to be extensions to the corresponding functions in the other **@ef_xxxx_driver** directories.
    * **ef_base_driver.m**  
      * Base class for drivers for specific schedulers this function lets us abstract the differences between schedulers to smaller files with less repetition.
    * **format_scheduler.m**  
      * Returns a string that represents a line for a single input data file on the given scheduler.
    * **make_job_dir.m**  
      * Helper function for creating the required state of a job folder.
    * **read_jobs.m**  
      * Returns a cellstr of jobids from the given htb file.
    * **submit_line.m**  
      * produces one line of scheduler dependent submit.sh output this part abstracts the common parts of each scheduler and passes it to the specific drivers to get the scheduler dependent line.
  * **ef_current_base.m**
    * Execute the batch pipeline defined by the current level of the job_struct structure created by pop_runhtb in the current base workspace.
  * **ef_exec_str.m**
    * This function generates the unique *.m files for each data file in the batch out of the template *.htb file by replacing all the string swaps specified in the config file. It also generates a string based on the config parameters to submit the remote job(s).
  * **ef_gen_m.m**
    * Based on job_struct parameters this function builds the *.m file that will be executed as a batch pipeline. This function is used on any job_struct cell whose software field is set to Octave, Matlab or None.
  * **ef_get_eegdims.m**
    * Gets dimensions of a given set file, we also cache these dimensions to avoid opening the file multiple times.
  * **get_valid_exec_func.m**
    * This function serves as a helper function by generating a list of all valid batch context drivers.
  * **mfile_name_gen.m**
    * This function serves as a helper function that offloads the generation of the file names for given tasks submitted by batch context.
  * **octave_exit_wrapper.m**
    * Function that wraps any script providing exit statuses to any failing Matlab/Octave script that doesn't receive a fatal signal.
    * **Note:** We are not aware of how this functions with scripts with command line options themselves.
  * **rsub_sys.m**
    * Submits the batch pipeline defined by job_struct structure created by pop_runhtb to the SHARCNET scheduler via system calls (given that this is being called by a Unix based OS [Linux or Mac]).

* **misc_func** 
  * **batch_strswap.m**  
    * Based on the batch_config.replace_string field and the optional inputs that are related to context_config. This function swaps key strings in a string array. This function is called by ef_gen_m to take the History Template Batch (*.htb) file and replaces the relevant key string instances with parameters from batch_config.replace_strings and context_config.
  * **file_strswap.m**  
    * Execute a string swap on a given file based on passed varargs. Functions as a find and replace in a given file.
  * **key_strswap.m**  
    * Replace any instance of a key string surrounded by brackets (e.g. [keystr]) in a given string array with its key value swap string.

* **pop_func** 
  * **find_hints_context_config.m**  
    * Returns the value of the varname from context_config.misc.
  * **pop_batch_edit.m**  
    * A GUI for creating new, loading old, editing and saving batch_config structures. There is a two step load function that allows the user to select multiple files from a browser then arrange the order within an edit field.
  * **pop_loadbatchconfig.m**  
    * A GUI for loading and ordering batch_config structures from file. The two step load procedure allows the user to select multiple files from a browser then arrange the order within an edit field. 
  * **pop_rfind.m**  
    * Search for BIDS compliant files inside of query folders.
  * **pop_runhtb.m**  
    * Populate and show a GUI for editing batch processing parameters and run history scripts on multiple input files with parameters specified in the batch_config and context_config structures found in the workspace.
  * **pop_savehtb.m**
    * Saves the current dataset as a history template file.
    * Saves the current dataset's history field to a text editable file with the extension "htb" (History Template Batching file). The history template batching file is a text file containing an EEGLAB dataset history that has been formated to be applied to several data files sequentially. The formatting of the history template batching files revolve around the input and output file names. More specifically, the file names are replaced with "[batch_dfn]" [batch Data File Name] (eg. "InputFName.raw" = "batch_dfn"). The file path string in the history template batch file is replaced with "[batch_dfp]" (batch Data File Path).

# Context
* **config_func** 
  * **contextconfig2propgrid.m**  
    * Translate the context_config structure into a class def object for PropertyGrid GUI editing.
  * **init_context_config.m**  
    * Creates a context_config classdef object containing the properties that hold context parameters for batch executing history template batching scripts. 
  * **propgrid2contextconfig.m**  
    * Translate the class def object for context_config PropertyGrid GUI editing into a structure.
  * **text2struct_cc.m**  
    * Read a formated text file into the workspace as a context_config structure.

* **misc_func** 
  * **context_strswap.m**  
    * Replace context key strings (e.g. [remote_user_name]) within a string array containing the appropriate variables taken from the context_config structure.

* **pop_func** 
  * **pop_context_edit.m**  
    * A GUI for creating new, loading old, editing and saving context_config structures.

# External
* **Property Grid:**  This folder contains many functions that are used but they are not unique and were not developed for this plugin.
* **ssh2_v2_m1_r6:**  This folder contains many functions that are used for the setup of the ssh network protocol for submitting remote jobs.
* **passwordEntryDialog.m**
  * Create a password entry dialog for entering a password that is visibly hidden. Java must be enabled for this function to work properly.

# Shared 
* **struct2text.m**  
  * Write a workspace structure to a human readable formatted text file.
* **tree_new.m**  
  * Returns a new blank tree structure that has methods that allow operations on the tree.


*** 

*Updated/Verified by Mike Cichonski on 2019-03-15*

[ :house: **Return to Main Page**](https://github.com/BUCANL/Vised-Marks/wiki) 
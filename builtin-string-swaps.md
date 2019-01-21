# Builtin String Swaps

Builtin String Swaps are string swaps that should be available for replacement in all scripts by default.

* batch_dfn
   * data file name
* batch_dfp
   * data file path
* mfile_name
   * name of mfile as specified by mfile_name in batch config
* batch_cd
   * current directory on local submission machine, avoid usage, for a remote current directory,use `cd` in scripts instead
* log
   * log directory as specified in batch context
* local_project
   * Likely the same as batch_cd, however is the local_project as specified in batch_context
* local_dependency
   *  as specified in batch_context
* remote_project_archive
   *  as specified in batch_context
* remote_project_work
   *  as specified in batch_context
* remote_dependency
   *  as specified in batch_context
* mount_archive
   *  as specified in batch_context
* mount_work
   *  as specified in batch_context

*Updated/Verified by Brad Kennedy on 2017-08-08*

[ :house: **Return to Main Page**](https://git.sharcnet.ca/bucanl_eeglab_extensions/batch_context/wikis/home)

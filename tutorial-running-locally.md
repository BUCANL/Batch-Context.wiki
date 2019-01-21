**Tutorial Navigation**:
[[1]](tutorial-requirements)
[[2]](tutorial-design)
[[3]](tutorial-creating-htb-files)
[[4]](tutorial-creating-config-files)
[[5]](tutorial-creating-a-context-configuration-file)
[6]
[[7]](tutorial-running-remotely)
[[8]](tutorial-completed-pipeline)

**Tables of Contents**

[[_TOC_]]

# Running your job locally
Running your job locally is easy. There a few restrictions with local jobs such as
* No session init
* Jobs must have a linear order
* Only valid fields are replace_string,  job_name, mfilename, m_init, software, and program_options
* Cannot run in Octave without using software = none (subject to change)
* No pipeline/job based parallelism

# Before you run
Since this tutorial doesn't really provide a useful output and is more designed to just show you how to make a pipeline it doesn't really matter what data you use so long as it works. If you have data formatted for EEGLAB you may go ahead and try it, otherwise you may use these test files:

[:cloud: OwnCloud at Westgrid](https://owncloud.westgrid.ca/index.php/s/0Rf5ekmbsEJLW6c)

Select two or more sets of files from the link and place the corresponding .set and .fdt in your `data/1_init` directory.

For our pipeline, our input data has to end in `_init.set`. This is due to the way we discover the correct input files for each stage using string swap.

1. Open `File > Batch > Run History Template Batch`
2. Click Load context config and select `config/contextconfig_local.cfg`
3. Click History file and select s01-s04 from `scripts/`
4. Click `Load batch config > Batch configuration file`  and select c01-c04 from `config/`
5. Click Data file or ESS Capsule
6. Select a data file ending in `.set`
7. From the main Run History Template Batch interface click `Ok` in the bottom right. The pipeline should commence.

You will see output in the main Matlab Command Window
![Screenshot_2017-08-11_14-08-21](/uploads/84d59e1e9268420a2e92b3c970b0cabe/Screenshot_2017-08-11_14-08-21.png)

If the pipeline was successful you will see a `[batch_dfn]_fin.set`. If you'd like you can view the ICA data using [vised_marks](https://git.sharcnet.ca/bucanl_eeglab_extensions/vised_marks) or by using `Plot > Component activations (scroll)` in EEGLAB.

*Updated/Verified by Brad Kennedy on 2017-08-15*

[ :arrow_up: Top of Page](#)  
[ :house: Home](home)
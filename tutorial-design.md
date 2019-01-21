**Tutorial Navigation**:
[[1]](tutorial-requirements)
[2]
[[3]](tutorial-creating-htb-files)
[[4]](tutorial-creating-config-files)
[[5]](tutorial-creating-a-context-configuration-file)
[[6]](tutorial-running-locally)
[[7]](tutorial-running-remotely)
[[8]](tutorial-completed-pipeline)

**Tables of Contents**

[[_TOC_]]

# Intro

Our pipeline will be based on the 
[eeg_pipe_asr_amica](https://git.sharcnet.ca/bucanl_pipelines/eeg_pipe_asr_amica)
pipeline so we can show the vast array of options and features available to batch_context.

Similar  to the 
[eeg_pipe_asr_amica](https://git.sharcnet.ca/bucanl_pipelines/eeg_pipe_asr_amica)
we will start with initialization, fork to several amica processes, then merge back into one process.

## Diagram

![diagram](/uploads/3a9555707c7523271f67076ae154e988/diagram.png)

## Description
* s01 will do a band pass on the raw input data. We assume the data has already been converted to EEGLAB data, if you don't have EEGLAB data we will provide some in later steps.
* s02-s03 will do Amica runs
* s04 will compare the least likelihoods and record them in the marks data

*Updated/Verified by Brad Kennedy on 2017-08-15*

[ :arrow_up: Top of Page](#)  
[ :house: Home](home)
This page outlines the various dependencies used throughout Bash Context.

## Operating System
Use of Batch Context is supported across all major operating systems.

Submitting jobs to a remote cluster requires a **ssh** environment and is operating system dependent. Various Linux and MacOS distributions come with ssh clients installed, while Windows will require an additional installation.

## Matlab
Batch Context in its current format requires Matlab for the GUI portion. However, most features of Batch Context are written with Octave compatibility in mind. Batch Context is tested and working in the two versions of Matlab we have available in our Lab. We will make an effort to support any newer version of Matlab. Please make an issue in our 
[repo](https://git.sharcnet.ca/bucanl_eeglab_extensions/batch_context/issues)
if you find a bug and we also accept 
[merge requests](https://git.sharcnet.ca/bucanl_eeglab_extensions/batch_context/merge_requests).

The versions we currently test with are
* Matlab 2012b
* Matlab 2015a

You only need Matlab for your local job submission and local job running.

## EEGLAB 
We support the newest stable version of EEGLAB, we will also accept 
[Merge Requests](https://git.sharcnet.ca/bucanl_eeglab_extensions/batch_context/merge_requests) 
for compatibility with future versions of EEGLAB.

The newest version of EEGLAB can be obtained from the 
[Swartz Center for Computational Neuroscience](https://sccn.ucsd.edu/eeglab/downloadtoolbox.php)
page.

# Install Batch Context
Using git
```bash
cd dependencies/eeg/plugins
git clone 'git@git.sharcnet.ca:bucanl_eeglab_extensions/batch_context.git'
```
Or just [download the zip from here](https://git.sharcnet.ca/bucanl_eeglab_extensions/batch_context) and extract it into dependencies/eeg/plugins
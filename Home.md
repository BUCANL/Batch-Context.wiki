The Batch Context extension for EEGLAB provides an interface for generating data 
processing pipelines and executing them on multiple data files either locally or 
on remote clusters. This extension also provides the tools needed to manage 
remote server addresses and facilitates working with remote environments.

## Benefits
* Provides a simple front end interface for researchers to batch process scripted analysis pipelines on multiple data files
* Save script and configuration files that contain everything that is required to replicate an analysis pipeline across data files or studies
* Run jobs on clusters in highly parallel environments
* Write your own adapters for your own custom schedulers in a contained way
* Submit jobs with dynamic resource parameters that optimize resource allocation leading to lower queue times in competitive resource allocation environments

## Video Tutorials
The two videos below are strongly recommended as a starting place for all Batch Context users as they illustrate GUI usage inside of EEGLAB.
* [Creating and running local htb files](https://www.youtube.com/watch?v=KKuX-k5hF1A)
* [Remote job submission and parameter configuration](https://www.youtube.com/watch?v=32axMVYFFBA)
 
## Getting Started
Running batch context typically requires the following properties:
1. [Installation](installation)
2. Data Files  
3. [Context Configuration Files](context-configuration-files)
4. [History Template Batch Files](script-files)
5. [Batch Configuration Files](Batch-Configuration-Files)
 
All of these components will need to be selected and/or loaded into the main batch context user interface before the batch can be executed. Running your data files in a batch is an effective way to execute scripted pipelines, modules or procedures on large sets of data files.  

## Reference and Help
* [Built-in String Swaps](built‐in-string-swaps)
* [Advanced String Swaps](advanced-string-swapping)
* [Function Reference](Function-Reference)
* [Scheduler Information](scheduler-information)
* [Dependencies](dependencies)
* [Contacting Us](contacting-us)
The batch_context extension for EEGLAB provides an interface for generating data 
processing pipelines and executing them on multiple data files either locally or 
on remote compute clusters. This extension also provides the tools needed to manage 
remote server addresses and facilitates working with remote environments. 
*** 

## Benefits
* Provides a simple front end interface for researchers to batch process scripted analysis pipelines on multiple data files
* Save script and configuration files that contain everything that is required to replicate an analysis pipeline across data files or studies
* Run jobs on clusters in highly parallel environments
* Write your own adapters for your own custom schedulers in a contained way
* Submit jobs with dynamic resource parameters that optimize resource allocation leading to lower queue times in competitive resource allocations

## Video Tutorials
* [Creating and running local htb files](https://www.youtube.com/watch?v=KKuX-k5hF1A)
* [Remote job submission and parameter configuration](https://www.youtube.com/watch?v=32axMVYFFBA)
 
# Getting Started!
Running batch context typically requires the following properties
1. Data Files  
2. [History Batch Files (Scripts)](script-files)   
3. [Context Configuration File](configuration-files)     
4. [Batch Configuration Files](https://git.sharcnet.ca/bucanl_eeglab_extensions/batch_context/wikis/configuration-files#batch-configuration-files-cfg)    
 
All of these components will need to be selected and/or loaded into the main batch context user interface before the batch can be executed. Running your data files in a batch is an effective way to execute scripted pipelines, modules or procedures on large sets of data files.  

**Reference and Help**
* [Builtin String Swaps](builtin-string-swaps)
* [Advanced String Swapping](advanced-string-swapping)
* [Linux/Mac versus Windows](operating-systems)
* [Contacting Us](contacting-us)te to the Free Software
Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA  02111-1307  USA*
# Batch Context
The batch_context extension for EEGLAB provides and interface for generating data 
processing pipelines and executing them on multiple data files either locally or 
on remote compute clusters. This extension also provides the tools needed to manages 
remote server addresses and facilitates working with a remote environments. 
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
* [Advanced String Swapping](adv-str-swap)
* [Linux/Mac versus Windows](operating-systems)
* [Contacting Us](contributing)

***  

## Attribution

*Code initially designed and written by James A. Desjardins (SHARCNET) with contributions from Andrew Lofts, Allan Campopiano, Brad Kennedy and Mike Cichonski supported by NSERC  to Sidney J. Segalowitz at the Jack and Nora Walker Centre for Lifespan Development Research (Brock University), Brain Canada funding to Alan C. Evans at the Montreal Neurological Institute and Hospital (McGill University), and a Dedicated Programming award from SHARCNET, Compute Ontario.*

*This package includes the following external tools from the Matlab File Share:
Property grid using JIDE implementation, by Levente Hunyadi*

*System applications that work well with the Context plugin include 
Meld 1.7 (or later), sshfs, and rsync.*  

## Copyright
Copyright (C) 2017 James Desjardins

*This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.*

*This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.*

*You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, write to the Free Software
Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA  02111-1307  USA*

*Updated/Verified by Brad Kennedy on 2017-08-01*

[ :arrow_up: Top of Page](#)  
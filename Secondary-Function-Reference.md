## version = eegplugin_batch_context(fig,try_strings,catch_strings)
```
eegplugin_batch_context() -Include the appropriate path to access plugin 
functions and add the relevant batch_context functions to EEGLAB GUI menu
items at EEGLAB start time.

Usage:
 >> [] = eegplugin_batch_context(fig,try_strings,catch_strings);

Graphical Interface:
This function adds the following menu items to the EEGLAB GUI at start time:
  File >
      context configuration
      batch >
          Save History Template Batching file (*.htb)
          Run history template batch
          Batch configuration

Required Inputs:
  fig             = handle of the main EEGLAB window
  try_string      = see: https://sccn.ucsd.edu/wiki/A07:_Contributing_to_EEGLAB#Creating_an_eegplugin_function
  catch_string    = see: https://sccn.ucsd.edu/wiki/A07:_Contributing_to_EEGLAB#Creating_an_eegplugin_function

Notes: This file is only called by eeglab.m at start time.

See also: eeglab(), pop_runhtb()

Copyright (C) 2013 BUCANL

Code originally written by James A. Desjardins with contributions from 
Allan Campopiano and Andrew Lofts, supported by NSERC funding to 
Sidney J. Segalowitz at the Jack and Nora Walker Canadian Centre for 
Lifespan Development Research (Brock University), and a Dedicated Programming 
award from SHARCNet, Compute Ontario.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA



```

## [Password, UserName] = passwordEntryDialog(varargin)
Documentation needed.

## example_propertygrid
```
Demonstrates how to use the property pane.

See also: PropertyGrid

Copyright 2010 Levente Hunyadi
```

## s = var2str(value)
```
Textual representation of any MatLab value.

Copyright 2009 Levente Hunyadi
```

## value = nestedfetch(obj, name)
```
Fetches the value of the named property of an object or structure.
This function can deal with nested properties.

Input arguments:
obj:
   the handle or value object the value should be assigned to
name:
   a property name with dot (.) separating property names at
   different hierarchy levels
value:
   the value to assign to the property at the deepest hierarchy
   level

Example:
   obj = struct('surface', struct('nested', 23));
   value = nestedfetch(obj, 'surface.nested');
   disp(value);  prints 23

See also: nestedassign

Copyright 2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/PropertyGrid/PropertyGridField.m
No functions found.

## jclass = javaclass(mtype, ndims)
```
Return java.lang.Class instance for MatLab type.

Input arguments:
mtype:
   the MatLab name of the type for which to return the java.lang.Class
   instance
ndims:
   the number of dimensions of the MatLab data type

See also: class

Copyright 2009-2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/PropertyGrid/JidePropertyGridField.m
No functions found.

## helpdialog(obj)
```
Displays a dialog to give help information on an object.

Examples:
helpdialog char
   gives information of character arrays
helpdialog plot
   gives help on the plot command
helpdialog(obj)
   gives help on the MatLab object obj

See also: helptext, msgbox

Copyright 2008-2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/PropertyGrid/SampleObject.m
No functions found.

## array = arrayfilter(fun, array)
```
Filter elements of array that meet a condition.

Copyright 2010 Levente Hunyadi
```

## list = javaArrayList(array)
```
Converts a MatLab array into a java.util.ArrayList.

Input arguments:
array:
   a MatLab row or column vector (with elements of any type)

Output arguments:
list:
   a java.util.ArrayList instance

See also: javaArray

Copyright 2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/PropertyGrid/PropertyType.m
No functions found.

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/PropertyGrid/MatrixEditor.m
No functions found.

## example_matrixeditor
```
Demonstrates how to use the matrix editor.

See also: MatrixEditor

Copyright 2010 Levente Hunyadi
```

## text = helptext(obj)
```
Help text associated with a function, class, property or method.
Spaces are removed as necessary.

See also: helpdialog

Copyright 2008-2010 Levente Hunyadi
```

## ind = strsetmatch(strset, struniversal)
```
Indicator of which elements of a universal set are in a particular set.

Input arguments:
strset:
   the particular set as a cell array of strings
struniversal:
   the universal set as a cell array of strings, all elements in the
   particular set are expected to be in the universal set

Output arguments:
ind:
   a logical vector of which elements of the universal set are found in
   the particular set

Copyright 2010 Levente Hunyadi
```

## strings = strsplit(string, adjoiner)
```
Splits a string into a cell array of strings.

Input arguments:
string:
   a string to split into a cell array
adjoiner:
   string separating each neighboring element

See also: pg_strjoin

Copyright 2008-2009 Levente Hunyadi
```

## obj = constructor(obj, varargin)
```
Sets public properties of a MatLab object using a name-value list.
Properties are traversed in the order they occur in the class definition.

Copyright 2008-2009 Levente Hunyadi
```

## h = findobjuser(fcn, tag)
```
Find handle graphics object with user data check.
Retrieves those handle graphics objects (HGOs) that have the specified
Tag property and whose UserData property satisfies the given predicate.

Input arguments:
fcn:
   a predicate (a function that returns a logical value) to test against
   the HGO's UserData property
tag (optional):
   a string tag to restrict the set of controls to investigate

See also: findobj

Copyright 2010 Levente Hunyadi
```

## example_propertyeditor
```
Demonstrates how to use the property editor.

See also: PropertyEditor

Copyright 2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/PropertyGrid/Contents.m
No functions found.

## string = pg_strjoin(adjoiner, strings)
```
Concatenates a cell array of strings.

Input arguments:
adjoiner:
   string separating each neighboring element
strings:
   a cell array of strings to join

See also: strsplit, cell2mat

Copyright 2008-2009 Levente Hunyadi
```

## obj = nestedassign(obj, name, value)
```
Assigns the given value to the named property of an object or structure.
This function can deal with nested properties.

Input arguments:
obj:
   the structure, handle or value object the value should be assigned to
name:
   a property name with dot (.) separating property names at
   different hierarchy levels
value:
   the value to assign to the property at the deepest hierarchy
   level

Output arguments:
obj:
   the updated object or structure, optional for handle objects

Example:
   obj = struct('surface', struct('nested', 10));
   obj = nestedassign(obj, 'surface.nested', 23);
   disp(obj.surface.nested);  prints 23

See also: nestedfetch

Copyright 2010 Levente Hunyadi
```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/PropertyGrid/SampleNestedObject.m
No functions found.

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/PropertyGrid/PropertyGrid.m
No functions found.

## result = objectEDT(constructor, varargin)
Documentation needed.

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/PropertyGrid/PropertyEditor.m
No functions found.

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/PropertyGrid/UIControl.m
No functions found.

## values = getclassfield(objects, field)
```
Field value of each object in an array or cell array.

See also: getfield

Copyright 2010 Levente Hunyadi
```

## arr = javaStringArray(str)
```
Converts a MatLab cell array of strings into a java.lang.String array.

Input arguments:
str:
   a cell array of strings (i.e. a cell array of char row vectors)

Output arguments:
arr:
   a java.lang.String array instance (i.e. java.lang.String[])

See also: javaArray

Copyright 2009-2010 Levente Hunyadi
```

## dependent = getdependentproperties(obj)
```
Publicly accessible dependent properties of an object.

See also: meta.property

Copyright 2010 Levente Hunyadi
```

## ssh2_struct = scp_simple_put(hostname, username, password, localFilename, remotePath, localPath, remoteFilename)
Documentation needed.

## ssh2_struct = scp(ssh2_struct)
Documentation needed.

## ssh2_struct = sftp_simple_get(hostname, username, password, remoteFilename, localPath, remotePath)
Documentation needed.

## ssh2_struct = sftp_get(ssh2_struct, remoteFilename, localPath, remotePath)
Documentation needed.

## ssh2_struct = ssh2(ssh2_struct, arg2, arg3, arg4, arg5)
Documentation needed.

## ssh2_struct = scp_put(ssh2_struct, localFilename, remotePath, localPath, remoteFilename)
Documentation needed.

## ssh2_struct = scp_get(ssh2_struct, remoteFilename, localPath, remotePath)
Documentation needed.

## ssh2_struct = sftp_put(ssh2_struct, localFilename, remotePath, localPath, remoteFilename)
Documentation needed.

## ssh2_struct = ssh2_config_publickey(hostname, username, pemFile, pemFilePassword, port)
Documentation needed.

## [ssh2_struct, command_result] = ssh2_command(ssh2_struct, command, enableprint)
Documentation needed.

## ssh2_struct = sftp(ssh2_struct)
Documentation needed.

## [command_result] = ssh2_command_response(ssh2_struct)
Documentation needed.

## ssh2_struct = ssh2_main(ssh2_struct)
Documentation needed.

## ssh2_struct = scp_simple_get(hostname, username, password, remoteFilename, localPath, remotePath)
Documentation needed.

## ssh2_struct = ssh2_setup(ssh2_struct)
Documentation needed.

## ssh2_struct = ssh2_config(hostname, username, password, port)
Documentation needed.

## ssh2_struct = sftp_simple_put(hostname, username, password, localFilename, remotePath, localPath, remoteFilename)
Documentation needed.

## command_result = ssh2_simple_command(hostname, username, password, command, enableprint)
Documentation needed.

## ssh2_struct = ssh2_close(ssh2_struct)
Documentation needed.

## ssh2_regression_testing()
Documentation needed.

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/external/ssh2_v2_m1_r6/examples/ssh2_examples.m
No functions found.

## job_struct=rsub_sys(job_struct, driver, sshfm_opts)
```
rsub_sys() - Submits the batch pipeline defined by job_struct structure 
created by pop_runhtb to the SHARCNET scheduler via system calls (given
that this is being called by a Unix based OS [Linux or Mac]).

Usage:
 >> job_struct=rsub_sys(job_struct, driver, password)

Required Inputs:
  job_struct = structure created by pop_runhtb that contains the
               combined information required to submit a batch pipeline 
               to the SHARCNET scheduler.
  driver     = scheduler driver
  sshfm_opts = password for sshfm if used, and other opts

Outputs:
  job_struct  = updated intput.

Notes:
  This function is called to submit a batch pipeline to the SHARCNET
  scheduler when the batch_config.exec_func is set to ef_sqsub and the
  "Remote submit communication method" is set to "system".

See also: pop_runhtb()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, Andrew Lofts, and
Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## dimensions = ef_get_eegdims(dfpath, dfname)
```
ef_get_eegdims() - gets dimensions of a given set file, we also cache
                   these dimensions to avoid opening the file multiple
                   times

Usage:
  >>  dimensions = ef_get_eegdims(dfpath, dfname)

Inputs:
  dfpath - data file path
  dfname - data file name

Outputs:
  dimensions - struct with 'channels' and 'samples' members

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mike Cichonski

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## cellstrexec = get_valid_exec_func()
```
This function serves as a helper function by generating a list of
all valid batch context drivers.

```

## job_struct=ef_current_base(job_struct)
```
ef_current_base() - Execute the batch pipeline defined by the current level 
of the job_struct structure created by pop_runhtb in the current base workspace.

Usage:
 >> job_struct=ef_current_base(job_struct)

Required Inputs:
  job_struct  = structure created by pop_runhtb that contains the
                combined infomration required to execute a batch pipeline.

Outputs:
  job_struct  = updated intput.

Notes:
  This function is called to execute a batch pipeline in the current base
  workspace when the batch_config.exec_func is set to ef_current_base.

See also: pop_runhtb()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, and Andrew Lofts

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## job_struct=ef_exec_str(job_struct)
```
ef_gen_m() - Based on job_struct parameters this function builds the *.m
file that will be executed as a batch pipeline. This function is used on any
job_struct cell whose software field is set to Octave, Matlab or None.

Usage:
 >> job_struct=ef_gen_m(job_struct)

Required Inputs:
  job_struct  = structure created by pop_runhtb that contains the
  combined infomration required to submit a batch pipeline to the
  SHARCNET scheduler.

Outputs:
  job_struct  = updated intput.

See also: pop_runhtb(), ef_current_base(), ef_sqsub()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, and Andrew Lofts

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## job_struct = ef_gen_m(job_struct)
```
ef_gen_m() - Based on job_struct parameters this function builds the *.m
file that will be executed as a batch pipeline. This function is used on any
job_struct cell whose software field is set to Octave, Matlab or None.

Usage:
 >> job_struct=ef_gen_m(job_struct)

Required Inputs:
  job_struct  = structure created by pop_runhtb that contains the
  combined infomration required to submit a batch pipeline to the
  SHARCNET scheduler.

Outputs:
  job_struct  = updated intput.

See also: pop_runhtb(), ef_current_base(), ef_sqsub()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, Andrew Lofts, and
Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## [ mfile_name ] = mfile_name_gen(mfile_name, datafname, histfname, job_name)
```
This function serves as a helper function that offloads the
generation of the file names for given tasks submitted by batch context.

```

## Face13/derivatives/BIDS-Lossless-EEG/code/dependencies/eeglab_lossless/plugins/batch_context/batch/exec_func/octave_exit_wrapper.m
No functions found.

## obj = ef_qsub_grid_driver()
```
ef_qsub_grid_driver() - subclass of ef_base_driver that implements a driver
                        sharcnet scheduler based on qsub

Usage:
  >>  driver = ef_qsub_grid_driver()
   
Outputs:
  driver  - for use with a scheduler

See also:
  @ef_qsub_driver/format_scheduler
  @ef_qsub_driver/read_jobs

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02

```

## out = read_jobs(~, result_str)
```
read_jobs() - returns a cellstr of jobids from the given htb file

Usage:
  >>  out = read_jobs(driver, result_str)

Inputs:
  driver     - the driver we are using, should be subtype of ef_base_driver
  result_str - results of the output of running the submission script,
               must be of type char
   
Outputs:
  out      - scheduler independent format for the concrete scheduler
             implementation

See also:
  pop_runhtb

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## out = format_scheduler(~, job_spec)
```
format_scheduler() - returns a string that represents a line for a
                     single input data file on the given scheduler

Usage:
  >>  out = format_scheduler(driver, job_spec)

Inputs:
  driver   - the driver we are using, should be subtype of ef_base_driver
  job_spec - scheduler independent format specified in
             @ef_base_driver/submit_line
   
Outputs:
  out      - scheduler dependent format for the concrete scheduler
             implementation

See also:
  @ef_base_driver/submit_line

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## out = read_jobs(driver, str)
```
read_jobs() - returns a cellstr of jobids from the given htb file

Usage:
  >>  out = read_jobs(driver, result_str)

Inputs:
  driver   - the driver we are using, should be subtype of ef_base_driver
  job_spec - results of the output of running the submission script
   
Outputs:
  out      - scheduler independent format for the concrete scheduler
             implementation

See also:
  pop_runhtb

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## out = format_scheduler(~, ~)
```
format_scheduler() - returns a string that represents a line for a
                     single input data file on the given scheduler

Usage:
  >>  out = format_scheduler(driver, job_spec)

Inputs:
  driver   - the driver we are using, should be subtype of ef_base_driver
  job_spec - scheduler independent format specified in
             @ef_base_driver/submit_line
   
Outputs:
  out      - scheduler dependent format for the concrete scheduler
             implementation

See also:
  @ef_base_driver/submit_line

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## obj = ef_base_driver()
```
ef_base_driver() - base class for drivers for specific schedulers
                   this function lets us abstract the differences between
                   schedulers to smaller files with less repetition 

Usage:
  >>  driver = ef_base_driver()
   
Outputs:
  driver  - for use with a scheduler

See also:
  @ef_base_driver/format_scheduler
  @ef_base_driver/make_job_dir
  @ef_base_driver/read_jobs
  @ef_base_driver/submit_line

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## outstr = submit_line(drive, tjob, data_filename_index, waitlist)
```
submit_line() - produces one line of scheduler dependent submit.sh output
                this part abstracts the common parts of each scheduler
                and passes it to the specific drivers to get the 
                scheduler dependent line

Usage:
  >>  outstr = submit_line(drive, tjob, data_filename_index, waitlist)

Inputs:
  driver              - the driver we are using, should be subtype of 
                        ef_base_driver
  tjob                - the current job, corresponds to a htb file
  data_filename_index - the current job index, this corresponds to
                        participants files
  waitlist            
   
Outputs:
  out      - scheduler independent format for the concrete scheduler
             implementation

See also:
  pop_runhtb

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## job = make_job_dir(drive, job)
```
make_job_dir() - Helper function for creating the required state of a job folder.

Usage:
  >>  make_job_dir(driver,job_struct);

Inputs:
  drive - Reference to object which specifies cluster configurations.
  job   - Specific submission information. See job_struct usage in pop_runhtb.

Outputs:
  An updated job_struct object with pathing information on each subject.

See also:
  pop_runhtb()


Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, Andrew Lofts,
                and Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## obj = ef_sqsub_driver()
```
ef_sqsub_driver() - subclass of ef_base_driver that implements a driver
                    sharcnet scheduler based on qsub

Usage:
  >>  driver = ef_sqsub_driver()
   
Outputs:
  driver  - for use with a scheduler

See also:
  @ef_sqsub_driver/format_scheduler
  @ef_sqsub_driver/read_jobs

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02

```

## out = read_jobs(~, result_str)
```
read_jobs() - returns a cellstr of jobids from the given htb file

Usage:
  >>  out = read_jobs(driver, result_str)

Inputs:
  driver     - the driver we are using, should be subtype of ef_base_driver
  result_str - results of the output of running the submission script,
               must be of type char
   
Outputs:
  out      - scheduler independent format for the concrete scheduler
             implementation

See also:
  pop_runhtb

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## out = format_scheduler(~, job_spec)
```
format_scheduler() - returns a string that represents a line for a
                     single input data file on the given scheduler

Usage:
  >>  out = format_scheduler(driver, job_spec)

Inputs:
  driver   - the driver we are using, should be subtype of ef_base_driver
  job_spec - scheduler independent format specified in
             @ef_base_driver/submit_line
   
Outputs:
  out      - scheduler dependent format for the concrete scheduler
             implementation

See also:
  @ef_base_driver/submit_line

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## out = read_jobs(~, result_str)
```
read_jobs() - returns a cellstr of jobids from the given htb file

Usage:
  >>  out = read_jobs(driver, result_str)

Inputs:
  driver   - the driver we are using, should be subtype of ef_base_driver
  job_spec - results of the output of running the submission script
   
Outputs:
  out      - scheduler independent format for the concrete scheduler
             implementation

See also:
  pop_runhtb

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## out = format_scheduler(~, job_spec)
```
format_scheduler() - returns a string that represents a line for a
                     single input data file on the given scheduler

Usage:
  >>  out = format_scheduler(driver, job_spec)

Inputs:
  driver   - the driver we are using, should be subtype of ef_base_driver
  job_spec - scheduler independent format specified in
             @ef_base_driver/submit_line
   
Outputs:
  out      - scheduler dependent format for the concrete scheduler
             implementation

See also:
  @ef_base_driver/submit_line

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## obj = ef_sbatch_driver()
```
ef_sbatch_driver() - subclass of ef_base_driver that implements a driver
                     for the slurm scheduler

Usage:
  >>  driver = ef_sbatch_driver()
   
Outputs:
  driver  - for use with a scheduler

See also:
  @ef_sbatch_driver/format_scheduler
  @ef_sbatch_driver/read_jobs

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## out=pop_rfind(projRoot, searchRoot)
```
pop_rfind() - Search for BIDS compliant files inside of query folders.

Usage:
  >>  pop_rfind(projRoot,searchRoot)

Inputs:
  projRoot       - Root name of the project.
  searchRoot     - Path to begin searching from.
   
Outputs:
  Formatted pop_runhtb compliant paths to each .set file inside of a
  given searchRoot folder.

See also:
  pop_runhtb();


Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Tyler K. Collins

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## batch_config = pop_batch_edit
```
pop_batch_edit() - A GUI for creating new, loading old, editing and
saving batch_config structures. There is a two step load function that
allows the user to select multiple files from a browser then arrange the
order within an edit field. 

Usage:
 >> pop_batch_edit

Graphical Interface: Accessed from EEGLAB menue File > Batch > Batch
                     configuration

  Get batch config file names: opens file browser to select *.cfg file(s).
  then populates the edit field with the file name list where the order
  of the files can be manipulated prior to opening them into the
  workspace.

  Clear/Load: Clear the current batch_config structure from the
  PropertyGrid field and load the batch_config structure(s) from the file
  list edit field.

  Save as: save a specific batch_config structure to a *.cfg file. If
  multiple batch_config structures are present in the PropertyGrid field
  a GUI will appear to specify which structure is to be saved.

  Clear/New: Clear the current batch_config structure from the
  PropertyGrig field and create a new empty batch_config structure.

  Cancel: Ignore changes and close the GUI.

  OK: Apply the current state of all PropertyGrid fields to the
  batch_config structure in the base workspace then close the GUI.

Required Inputs: Defaults to loading the context_config structure from
                 the base workspace if present.

Optional Inputs:

Outputs: Stores batch_config structure in the base workspace.

Notes: As with all PropertyGrid GUIs any edited field must be terminated
(e.g. click on another field or Enter) before the the inputs will be registered.
If a field is modified without a termination the edit will be ignored
when OK is clicked.

See also: pop_runhtb()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, and Andrew Lofts

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## pop_loadbatchconfig(fname,fpath)
```
pop_loadbatchconfig() - A GUI for loading and ordering batch_config structures
from file. The two step load procedure allows the user to select multiple 
files from a browser then arrange the order within an edit field. 

Usage:
 >> pop_loadbatchconfig(fname,fpath)

Graphical Interface: Accessed from the pop_runhtb GUI button "Load
batch_config".

  Batch configuration file: opens file browser to select *.cfg file(s),
  then populated the edit field with the file name list where the order
  of the files can be manipulated prior to opening them into the workspace.

  Cancel: Ignore changes and close the GUI.

  OK: Load the batch_config *.cfg files (in the order listed) into 
  batch_config structure in the base workspace then close the GUI.

Required Inputs:
  fname  = List of file names to load into the batch_config structure.

  fpath  = Path to the listed batch_config files listed in fname.

Notes: If the inputs are empty launch the GUI.

Outputs: Stores batch_config structure in the base workspace. 

See also: pop_runhtb()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, and Andrew Lofts

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## pop_runhtb(htb_fname, htb_fpath, input_fname, input_fpath)
```
pop_runhtb() - populate and show a GUI for editing batch processing parameters 
and run history scripts on multiple input files with parameters specified in 
the batch_config and context_config structures found in the workspace.

Usage:
  >>  pop_runhtb(htb_fname,htb_fpath,input_fname,input_fpath);

Inputs:
  htb_fname       - Name(s) of history template file(s).
  htb_fpath       - Path of history template file(s).
  input_fname     - Name(s) of input file(s).
  input_fpath     - Path of batch file(s)
   
Outputs:
  Although not stated in the call, this function creates the job_struct
  structure that is pased to subsequent functions that executes the batch 
  pipelines. The job_struct structure contains all of the information 
  (combined from htb_fname, input_fname, batch_config and context_config) 
  that is required to execute a batch pipeline. 

See also:
  pop_savehtb(), pop_batch_edit(), pop_context_edit() 


Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, Andrew Lofts,
                and Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## rval = find_hints_context_config(context_config, varname)
```
find_hinsts_context_config() - returns the value of the varname from
                               context_config.misc

Usage:
  >> rval = find_hints_context_config(context_config, varname)

Inputs:
  context_config - context_config from batch context
  varname        - name of variable in [<variable>] any/string

Outputs:
  rval           - the string from the context_config.misc right side
  

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA
```

## com = pop_savehtb(EEG, htb_fname, htb_fpath)
```
pop_savehtb() - Saves the current dataset as a history template file.

  Saves the current dataset's history field to a text editable file with
  the extension "htb" (History Template Batching file). The history
  template batching file is a text file containing an EEGLAB dataset
  history that has been formated to be applied to several data files
  sequentially. The formatting of the history template batching files
  revolve around the input and output file names. More specifically, the
  file names are replaced with "[batch_dfn]" [batch Data File Name] (eg. "InputFName.raw" =
  "batch_dfn"). The file path string in the history template batch file
  is replaced with "[batch_dfp]" [batch Data File Path].

  Example dataset history conveted to htb format. This example loads an
  existing dataset, performs ICA then saves the output to the hard drive:

  dataset history =

  EEG = pop_loadset( 'filename', '26CP_FHO.cat2.set', 'filepath', 'analysis/data');
  EEG = pop_runica(EEG,  'icatype', 'runica', 'dataset',1, 'options',{ 'extended',1});
  EEG = pop_saveset( EEG, 'filename','26CP_FHO_ica.set','filepath','analysis/data');
  pop_savehtb( EEG, 'DefaultICA.htb', 'C:\Research\BUCANL\UW06\EmotionalFHO\ICA\Exploration\Drafts\InterpTest\');

  resulting htb file string =

  EEG = pop_loadset( 'filename', '[batch_dfn]', 'filepath', '[batch_dfp]');
  EEG = pop_runica(EEG,  'icatype', 'runica', 'dataset',1, 'options',{ 'extended',1});
  EEG = pop_saveset( EEG, 'filename','[batch_dfp,.,-2]_ica.set','filepath','[batch_dfp]');


  Note:

  1 - Running history template batch files that contain [batch_dfn] as the
      input file name and the output file name will overwrite the data without
      asking for permission.
  3 - While the savehtb function attempts to format the current dataset
      history to be compatible with the runhtb function, it
      is advised to look over the htb file before batching procedures with
      the pop_runhtb function. Some input values may need
      to be replaced with variable names (eg. If input files have varying
      numbers of channels a pop_function that requires as input the index
      of the last channel will by default list the channel index, say "129".
      In the htb file the "129" index value should be changed to the
      variable name "EEG.nbchan").
  4 - This function will only recognize the input file name from specific
      data loading functions. The currently recognized load functions are;
      pop_loadset, pop_readegi, pop_loadbv, pop_loadcnt or pop_ImportERPscoreFormat.

Usage:
  >>  savehtb( EEG, htb_fname, htb_fpath );

Inputs:
  EEG          - EEG structure.
  htb_fname    - Name of template file.
  htb_fpath    - Path of template file.

Outputs:
  write *.htb file to disk.

See also:
  pop_runhtb()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, Andrew Lofts and 
                Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not,
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA


```

## batch_config=init_batch_config()
```
init_batch_config() - Creates a batch_config classdef object containing the 
properties that hold parameters for batch executing history template 
batching scripts. 

Notes: The batch_config structure is only translated into an object at
the time of being displayed in the PropertyGrid GUI. Once that the GUI is
closed it is translated back to a structure and is only handled as a
structure by other functions and the workspace.

See also: pop_runhtb(), pop_batch_edit(), propgrid2batchconfig()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, Andrew Lofts,
                and Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## batchconfig = propgrid2batchconfig(propgrid,batchconfig)
```
propgrid2batchconfig() - Translate the class def object for batch_config
PropertyGrid GUI editing into a structure. 


Usage:
 >> batchconfig = propgrid2batchconfig(propgrid,batchconfig);

Graphical Interface:

Required Inputs:
  propgrid      = class def object to be translated into batch_config
                  structure.

  batch_config  = batch_configuration structure created from
                  pop_batch_edit. If empty a new one is created 
                  via init_batch_config.

Outputs:
   batchconfig  = structure containing parameters for the batch
                  execution of history template batch scripts.

Notes: The batch_config structure is only translated into an object at
the time of being displayed in the PropertyGrid GUI. Once that the GUI is
closed it is translated back to a structure and is only handled as a
structure by other functions and the workspace.


See also: pop_runhtb(), pop_batch_edit(), init_batch_config()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, and Andrew Lofts

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## batch_config=text2struct_bc(fname)
```
text2struct_bc() - Read a formated text file into the workspace as a
batch_config structure.


Usage:
 >> batch_config=text2struct_bc(fname)

Graphical Interface:

Required Inputs:
  fname         = Name of the formated text file to read.

Optional Inputs:

Outputs:
   batch_config = Structure containing parameters for HIstory Template
                  Batching file execution.

See also: pop_loadbatchconfig, pop_batch_edit(), pop_runhtb()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## properties = batchconfig2propgrid(batchconfig)
```
batchconfig2propgrid() - Translate the batch_config structure into a class 
def object for PropertyGrid GUI editing.


Usage:
 >> properties = batchconfig2propgrid(batchconfig, scheduler);

Graphical Interface:

Required Inputs:
  batch_config      - batch_configuration structure created from
                      pop_batch_edit.
  scheduler         - string to use as a hint to find the scheduler
                      documentation for options

Optional Inputs:

Outputs:
   properties    = properties of class def object to be displayed in
   PropertyGrid GUIs

Notes: The batch_config structure is only translated into an object at
the time of being displayed in the PropertyGrid GUI. Once that the GUI is
closed it is translated back to a structure and is only handled as a
structure by other functions and the workspace.

See also: pop_runhtb(), pop_batch_edit()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, Andrew Lofts,
                Michael Cichonski, and Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## out = config_parse(in)
```
config_parse() - parses the input text by line based on the number of
                   indentantion specifies if it is on the root level
                   or the second level into a tree structure

Usage:
 >> out = config_parse(in)

Inputs:
    in - text, delimited by newlines with indentation specifying the
         depth it resides in the tree

Outputs:
  out  - A tree created by tree_new that has a root a index 1 with
         top-level children (or settings) below that and
         their values below them

See:
  tree_new
  config_parse_multilevel

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## out = config_parse_multilevel(in)
```
config_parse_multilevel() -
                   parses the input text by line based on the number of
                   indentantion specifies if it is on the root level
                   or any level below that

Usage:
 >> out = config_parse(in)

Inputs:
    in - text, delimited by newlines with indentation specifying the
         depth it resides in the tree

Outputs:
  out  - A tree created by tree_new that has a root a index 1 with
         top-level children and all levels below that

See:
  tree_new
  config_parse

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## tmp_histstr=batch_strswap(tmp_histstr,batch_config,varargin)
```
batch_strswap() - Based on the batch_config.replace_string field and the optional inputs 
that are related to context_config. This function swaps key strings in a string
array. This function is called by ef_gen_m to take the History Template Batch (*.htb) file
and replaces the relevant key string instances with parameters from
batch_config.replace_strings and context_config.

Usage:
 >> tmp_histstr=batch_strswap(tmp_histstr,batch_config,varargin)

Required Inputs:
  tmp_histstr   = String obtained from reading a History Template Batch
                  file (*.htb) that contains key strings to be swapped (e.g.
                  [batch_dfn]).

  batch_config  = Structure containing the replace_strings field. This
                  field contains key string pairs that define portions of
                  a string array that will be replaced with variables. The 
                  form of the key string pairs are a cell array of strings 
                  such that each string is a comma separated key val pair 
                  (e.g. {'[key1],val1';key2,val2'}). Keys in the text array
                  are strings surrounded by brackets (e.g. [keystring]). Keys 
                  listed in the replace_strings field do not require brackets.

Optional Inputs:
  datafname        = The name of the data file. This is swapped into any 
  instance of [batch_dfn] within the tmp_histstr input array. This is
  typically obtained via the data file selection in pop_runhtb (EEGLAB
  menu File > Batch > Run history template batch).

  datafpath        = The name of the data path. This is swapped into any 
  instance of [batch_dfp] within the tmp_histstr input array. This is
  typically obtained via the data file selection in pop_runhtb (EEGLAB
  menu File > Batch > Run history template batch).

  log              = The name of the log path (where standard output files 
  are sent). This is swapped into any instance of [batch_dfp] within the 
  tmp_histstr input array. This is typically obtained from
  context_config.log.

  local_project    = The name of the absolute root path of the current 
  study folder structure. This is swapped into any instance of 
  [local_project] within the tmp_histstr input array. This is typically 
  obtained from context_config.log.

  local_dependency = The name of the absolute or relative path (from 
  local_project) of the folder containging functions that need to be 
  added to the Octave/Matlab path. This is swapped into any instance of 
  [local_dependency] within the tmp_histstr input array. This is typically 
  obtained from context_config.local_dependency. 

  remote_project_archive = The name of the absolute path of an archive 
  folder at the remote location. This is swapped into any instance of 
  [remote_project_archive] within the tmp_histstr input array. This is 
  typically obtained from context_config.remote_project_archive.

  remote_project_work = The name of the absolute path of the work 
  folder at the remote location. This is swapped into any instance of 
  [remote_project_work] within the tmp_histstr input array. This is 
  typically obtained from context_config.remote_project_work.

  remote_dependency = The name of the absolute path of the dependency 
  folder at the remote location. This is swapped into any instance of 
  [remote_dependency] within the tmp_histstr input array. This is 
  typically obtained from context_config.remote_dependency.

  mount_archive = The name of the absolute or relative path (from 
  local_project) of the folder in which to mount the remote archive 
  directory (remote_project_archive). This is swapped into any instance of 
  [mount_archive] within the tmp_histstr input array. This is typically 
  obtained from context_config.mount_archive.

  mount_work = The name of the absolute or relative path (from 
  local_project) of the folder in which to mount the remote work 
  directory (remote_project_work). This is swapped into any instance of 
  [mount_work] within the tmp_histstr input array. This is typically 
  obtained from context_config.mount_work.

Outputs:
  tmp_histstr = updated intput in which instances of key strings have
                been swapped with their respective val strings.

See also: pop_runhtb(), ef_gen_m(), key_strswap()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, and Andrew Lofts

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA


```

## instr=key_strswap(instr,keystr,swapstr)
```
key_strswap() - Replace any instance of a key string surrounded by brackets
(e.g. [keystr]) in a given string array with its key value swap string. 

Usage:
 >> instr=key_strswap(instr,keystr,swapstr)

Required Inputs:
  instr      = A string array that contains instances of a key string
               that are to be replaced with key value swap strings.

  keystr     = A string that can be found in the instr surrounded by
               brackets (e.g. [fname]) and that is to be replaced with 
               the characters in swapstr.

  swapstr    = A string that will replace any instance of the keystr 
               (surronded by brackets) in the instr.

Outputs:
  instr       = Updated instr with instances of keystr replaced swapst

Notes: key_strswap is capable of replacing portions of the keystr
instances in instr by adding comma separated options within the bracketed
key strings in the instrin text. In its simplest form key_strswap replaces
all instances of keystr in instr with swapstr. For example, given:

  instr   ='The name of the input file is [infname]'
  keystr  ='infname'
  swapstr ='ABC_s01_task1_raw.set'

... instr=key_strswap(instr,keystr,swapstr); would result in:
instr = 'The name of the input file is ABC_s01_task1_raw.set'

By specifying specific swapstr characters within instr it is also
possible to manipulate how the swapstr ends up being expressed in the
resulting instr. This can be valuable when generating an
ourput filename given an input file name in swapstr. For example, if we
want to truncate the beginning of the infname and change the suffix of
the infname when generating the output file name we could modify instr
such that:

  instr   ='The name of the output file is [_,1,infname,_,-1]_out.set'

... instr=key_strswap(instr,keystr,swapstr); would result in:
instr = 'The name of the output file is s01_task1_out.set'

The optional character and index options in the instr bracketed key
string text determine what portions of the swapstr gets placed into the
instr. Starting with "[_,1...", this cuts off the beginning of
infname (because these optional characters preceed infname within the brackets) at
(and including) the first "_" character from the left ("1" means first
from the left). Then "...infname,_,-1]" cuts off the training part of
infname (because these optional characters follow infname within the
brackets) starting (and including) the final "_" character ("-1"
indicates first from the right) in swapstr. Because key_strswap only
replaces the keystr instances up-to and including the bracket, The
"..]_out.set" ends up being appended to the end of the keystr in the
resulting instr.

See also: ef_gem_m(), batch_strswap()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, and Andrew Lofts

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## swapstr=file_strswap(fname,varargin)
```
file_strswap() - Execute a string swap on a given file based on passed varargs.
                 Functions as a find and replace in a given file.
Usage:
 >> newstr = file_strswap(fname, varargin)

Required Inputs:
  fname   = File name to execute swaps on. This function opens the file
			  internally.

Optional Inputs:
	Any given pair of strings to swap. See Batch Context documentation for
	proper syntactical usage.

Outputs:
  swapstr = Updated output in which instances of key strings have
            been swapped with their respective val strings.

See also: pop_runhtb(), key_strswap()

Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by James A. Desjardins, Allan Campopiano, and Andrew Lofts

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## struct2text(instruct,savename)
```
struct2text() - Write a workspace structure to a human readable formated text file.


Usage:
 >> struct2text(instruct,savename)

Graphical Interface:

Required Inputs:
  instruct   = Name of the workspace structure to be writen to text file.

  fname      = Name of the formated text file to be writen.

Optional Inputs:

Outputs:

Notes:

Typical use:

See also: pop_batch_edit, pop_context_edit(),

Copyright (C) 2013 BUCANL

Code originally written by Allan Campopiano with contributions from 
James Desjardins and Andrew Lofts, supported by NSERC funding to 
Sidney J. Segalowitz at the Jack and Nora Walker Canadian Centre for 
Lifespan Development Research (Brock University), and a Dedicated Programming 
award from SHARCNet, Compute Ontario.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA


```

## res = tree_new()
```
tree_new() - returns a new blank tree structure that has methods that allow
             operations on the tree

Usage:
  >>  tree = tree_new();
  >>  [element] = tree.get(tree, elementid)
  >>  [tree, node] = tree.add(tree, parent, element)
  >>  [tree] = tree.remove(tree, elementid)
  >>  [children] = tree.get_children(tree, elementid);
  >>  [tree] = tree.garbage_collect();
         - cleans the tree structure if necessary
  

Inputs:
  tree     - the tree structure
  element  - the element to be stored
  elementid- target element id
  parent   - the element id of the parent
   
Outputs:
  tree     - the tree structure with member functions
  element  - stored element in the tree
  node     - element id of the new node
  children - cell array of children element ids


Copyright (C) 2017 Brock University Cognitive and Affective Neuroscience Lab

Code written by Mae Kennedy

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA


```

## context_config = pop_context_edit
```
pop_context_edit() - A GUI for creating new, loading old, editing and
saving context_config structures.

Usage:
 >> pop_context_edit

Graphical Interface: Accessed from EEGLAB menu File > Context configuration

  Load context config: Opens file browser to select *.cfg file.

  Save as: Saves the context_config structure to a *.cfg file.

  Clear: Clear the current context_config structure from the
  PropertyGrig field and create a new empty context_config structure.

  Cancel: Ignores changes and close the GUI.

  OK: Applies the current state of all PropertyGrid fields to the
  context_config structure in the base workspace then close the GUI.

Required Inputs: Defaults to loading the context_config structure from
the base workspace if present.

Outputs: Stores context_config structure in the base workspace.

Notes: As with all PropertyGrid GUIs any edited field must be terminated
(e.g. click on another field or Enter) before the inputs will be registered.
If a field is modified without a termination the edit will be ignored
when OK is clicked.

See also: pop_runhtb()

Copyright (C) 2013 BUCANL

Code originally written by James A. Desjardins with contributions from 
Allan Campopiano and Andrew Lofts, supported by NSERC funding to 
Sidney J. Segalowitz at the Jack and Nora Walker Canadian Centre for 
Lifespan Development Research (Brock University), and a Dedicated Programming 
award from SHARCNet, Compute Ontario.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## context_config=init_context_config
```
init_context_config() - Creates a context_config classdef object containing the 
properties that hold context parameters for batch executing history template 
batching scripts. 

Notes: The context_config structure is only translated into an object at
the time of being displayed in the PropertyGrid GUI. Once that the GUI is
closed it is translated back to a structure and is only handled as a
structure by other functions and the workspace.

See also: pop_runhtb(), pop_context_edit(), propgrid2contextconfig()

Copyright (C) 2013 BUCANL

Code originally written by James A. Desjardins with contributions from 
Allan Campopiano and Andrew Lofts, supported by NSERC funding to 
Sidney J. Segalowitz at the Jack and Nora Walker Canadian Centre for 
Lifespan Development Research (Brock University), and a Dedicated Programming 
award from SHARCNet, Compute Ontario.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA

```

## properties = contextconfig2propgrid(contextconfig)
```
contextconfig2propgrid() - Translate the context_config structure into a class 
def object for PropertyGrid GUI editing.

Usage:
 >> properties = contextconfig2propgrid(contextconfig);

Required Inputs:
  context_config      = context configuration structure created from
                        pop_context_edit.

Outputs:
   properties    = properties of class def object to be displayed in
                   PropertyGrid GUIs

Notes: The context_config structure is only translated into an object at
the time of being displayed in the PropertyGrid GUI. Once that the GUI is
closed it is translated back to a structure and is only handled as a
structure by other functions and the workspace.

See also: pop_runhtb(), pop_context_edit()

Copyright (C) 2013 BUCANL

Code originally written by James A. Desjardins with contributions from 
Allan Campopiano and Andrew Lofts, supported by NSERC funding to 
Sidney J. Segalowitz at the Jack and Nora Walker Canadian Centre for 
Lifespan Development Research (Brock University), and a Dedicated Programming 
award from SHARCNet, Compute Ontario.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA


```

## contextconfig = propgrid2contextconfig(propgrid)
```
propgrid2contextconfig() - Translate the class def object for context_config
PropertyGrid GUI editing into a structure. 

Usage:
 >> contextconfig = propgrid2contextconfig(propgrid);

Required Inputs:
  propgrid      = class def object to be translated into context_config
                  structure.

Outputs:
   contextconfig    = structure containing context parameters for the batch
                      execution of history template batch scripts.

Notes: The context_config structure is only translated into an object at
the time of being displayed in the PropertyGrid GUI. Once that the GUI is
closed it is translated back to a structure and is only handled as a
structure by other functions and the workspace.

See also: pop_runhtb(), pop_context_edit(), init_context_config()

Copyright (C) 2013 BUCANL

Code originally written by James A. Desjardins with contributions from 
Allan Campopiano and Andrew Lofts, supported by NSERC funding to 
Sidney J. Segalowitz at the Jack and Nora Walker Canadian Centre for 
Lifespan Development Research (Brock University), and a Dedicated Programming 
award from SHARCNet, Compute Ontario.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA


```

## context_config=text2struct_cc(fname)
```
text2struct_cc() - Read a formated text file into the workspace as a
context_config structure.

Usage:
 >> context_config=text2struct_cc(fname)

Required Inputs:
  fname            = Name of the formated text file to read.

Outputs:
   context_config  = Structure containing context parameters for History Template
                     Batching file execution.

See also: pop_context_edit(), pop_runhtb()

Copyright (C) 2013 BUCANL

Code originally written by Allan Campopiano with contributions from 
James Desjardins and Andrew Lofts, supported by NSERC funding to 
Sidney J. Segalowitz at the Jack and Nora Walker Canadian Centre for 
Lifespan Development Research (Brock University), and a Dedicated Programming 
award from SHARCNet, Compute Ontario.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA


```

## outstr=context_strswap(instr)
```
context_strswap() - replace context key strings (e.g. [remote_user_name])
within a string array containing the appropriate variables taken from the
context_config structure.

Usage:
 >> outstr=context_strswap(instr);

Required Inputs:
  instr       = A string array containing context key string. Accepted
  context key strings are the filed names from context_config surrounded
  by brackets "[]". The complete list of context key strings is:
      [cd]
      [local_project]
      [local_dependency]
      [log]
      [remote_user_name]
      [remote_exec_host]
      [remote_project_archive]
      [remote_project_work]
      [remote_dependency]
      [mount_archive]
      [mount_work]
  Other key strings can be added via the misc field of context_config in
  which key val pairs can be added as a cell array of strings (e.g.
  {'[key1] val1';'[key2] val2'}).

Outputs:
   outstr     = Instring with all instances of key strings swapped based
                on context_config fields.

Typical use: This function is used to convert the system commands
(system_cmds field) into executable commands called by the "system"
button in the pop_context_edit GUI.

See also: pop_context_edit()

Copyright (C) 2013 BUCANL

Code originally written by James A. Desjardins with contributions from 
Allan Campopiano and Andrew Lofts, supported by NSERC funding to 
Sidney J. Segalowitz at the Jack and Nora Walker Canadian Centre for 
Lifespan Development Research (Brock University), and a Dedicated Programming 
award from SHARCNet, Compute Ontario.

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program (LICENSE.txt file in the root directory); if not, 
write to the Free Software Foundation, Inc., 59 Temple Place,
Suite 330, Boston, MA  02111-1307  USA



```


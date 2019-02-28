History Batch Files (.htb) are a Matlab framework created for Batch Context that contain function calls, where specific function inputs are controlled by String Swaps. This framework acts as a template for batches of tasks and have their unique properties modified by a respective batch configuration file.

## String Swap
String swapping is the engine which drives Batch Context. It can be conceptualized as a "Find and Replace" from programs like Microsoft Word, but for function inputs. Swap Strings are signaled by a unique indentifier wrapped in square brackets, as seen in the code snippet below.

```
    [in_path], analysis/data/1_init
    [low_bound], .1
    [high_bound], 30
    [out_path], analysis/data/2_preproc
```

The strength of this system is that it offloads the potentially difficult job of managing parameter values to a secondary file without needing to modify important script files.

Swap Strings come in two forms. Firstly, built-in string swaps that are available to every single HTB regardless of config, as outlined on the [Built‐in String Swaps](Built‐in-String-Swaps) page.

The swap string [batch_dfn] is one of a few special strings as it automatically takes its information from the loaded data set files.     
![newstrswap](/uploads/9f8d8151adde97d5ddc8979eb612067c/newstrswap.png)
When these .m files are executed in matlab they will perform the code that is now complete.

You can have any number of swap strings and for any type of variable, as the strings are swapped out for their values before the code is run.
***  

 Please refer to [Configuration](configuration-files) for more information on how to give your swap strings values from inside the configuration file. Additional swapping information can be found [here](advanced-string-swapping).

***  

## Example
Below are two examples illustrating the string swap process with a built-in replace and a user defined string swap.

**Loading Data Files:** The strings [batch_dfn] and [in_path] are waiting to be replaced.  
```matlab
%%LOAD DATASET... 
disp('Loading set file: [batch_dfn]...');
tic;
EEG = pop_loadset('filename','[batch_dfn]','filepath','[in_path]');
EEG = eeg_checkset( EEG );
disp('TIME TO: LOAD DATASET...');
toc
```

**After string swap:** Both [batch_dfn] and [in_path] have been exchanged out for their respective strings.    
```matlab  
%%LOAD DATASET... 
disp('Loading set file: datafile1.set...');
tic;
EEG = pop_loadset('filename','datafile1_mrg.set','filepath','analysis/data/1_init');
EEG = eeg_checkset( EEG );
disp('TIME TO: LOAD DATASET...');
toc
```

**Before string swap:** The string [low_bound] is waiting to be replaced.  
```matlab
%%FILTER HIGH PASS...
disp('High pass filtering the data...');
tic;
EEG=pop_eegfiltnew(EEG,[],[low_bound_hz],[],true,[],0);
EEG.setname='filtHP';
EEG = eeg_checkset( EEG );
disp('TIME TO: FILTER HIGH PASS...');
toc
```

**After string swap:** The previous [low_bound] has been replaced.    
```matlab
%%FILTER HIGH PASS...
disp('High pass filtering the data...');
tic;
EEG=pop_eegfiltnew(EEG,[],0.1,[],true,[],0);
EEG.setname='filtHP';
EEG = eeg_checkset( EEG );
disp('TIME TO: FILTER HIGH PASS...');
toc
```
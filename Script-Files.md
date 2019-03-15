History Batch Files (.htb) are a Matlab framework created for Batch Context that contain function calls, where specific function inputs are controlled by String Swaps. This framework acts as a template for batches of tasks and have their unique properties modified by a respective batch configuration file.

## String Swap
String swapping is the engine which drives Batch Context. It can be conceptualized as a "Find and Replace" from programs like Microsoft Word, but for function inputs. String Swaps are signaled by a unique indentifier wrapped in square brackets, as seen in the code snippet below.

```
    [in_path], analysis/data/1_init
    [low_bound_hz], .1
    [high_bound_hz], 30
    [out_path], analysis/data/2_preproc
```

The strength of this system is that it offloads the potentially difficult job of managing parameter values to a secondary file without needing to modify important script files.

String Swaps come in two forms. The first form is built-in String Swaps that are available to every single HTB regardless of config, as outlined on the [Built‐in String Swaps](Built‐in-String-Swaps) page. The second form is user created String Swaps as shown in the above code snippet.

All String Swaps adhere to the customization outlined in the [Advanced String Swapping](Advanced-String-Swapping) page.

Creation of configuration files containing String Swaps are outlined in the [Batch Configuration Files](Batch-Configuration-Files) page.

## Example
Below are two examples illustrating the String Swap process. The first uses a built-in String Swap, while the second uses a swap from an imagined outside configuration file.

**Loading Data Files:** The strings [batch_dfn] and [batch_dfp] are waiting to be replaced.  
```matlab
%%LOAD DATASET... 
disp('Loading set file: [batch_dfn]...');
tic;
EEG = pop_loadset('filename','[batch_dfn]','filepath','[batch_dfp]');
EEG = eeg_checkset( EEG );
disp('TIME TO: LOAD DATASET...');
toc
```

**After string swap:** Both [batch_dfn] and [batch_dfp] have been exchanged out for their respective strings.    
```matlab  
%%LOAD DATASET... 
disp('Loading set file: datafile1.set...');
tic;
EEG = pop_loadset('filename','datafile1_mrg.set','filepath','analysis/data/1_init');
EEG = eeg_checkset( EEG );
disp('TIME TO: LOAD DATASET...');
toc
```

**Before string swap:** The string [low_bound_hz] is waiting to be replaced.  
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

**After string swap:** The previous [low_bound_hz] has been replaced.    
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
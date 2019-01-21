# Creating HTB Files
HTB files are just regular Matlab files with template placeholders. They may also be command line patterns that start binary programs, as with Amica. This page outlines how to create two htb scripts that are to run in series.

## Bandpass Example

```matlab
disp('Loading set file: [batch_dfn]...');
EEG = pop_loadset('filename', '[batch_dfn]', 'filepath', '[in_path]');
EEG = eeg_checkset(EEG);
EEG = pop_eegfiltnew(EEG, [low_bound_hz], [high_bound_hz]);
disp('Saving output: [batch_dfn,_,-1]_bandpass.set');
EEG = pop_saveset( EEG, 'filename','[batch_dfn,_,-1]_bandpass.set', ...
    'filepath', '[out_path]');

disp('Writing Amica param file')

make_amica_param = @(n) ...
    file_strswap('config/amica-default.param', ...
    '[repstr_fdt_fname]', '[out_path]/[batch_dfn,_,-1]_bandpass.fdt', ...
    '[repstr_outpath]', ['[out_path]/[batch_dfn,_,-1]_amicaout_', num2str(n)], ...
    '[repstr_nbchan]', num2str(EEG.nbchan), ...
    '[repstr_pnts]', sprintf('%12.0f',EEG.pnts), ...
    '[repstr_pca]', num2str(EEG.nbchan));

swapstr_1 = make_amica_param(1);
swapstr_2 = make_amica_param(2);

fidparam = fopen('[out_path]/[batch_dfn,_,-1]_1.param', 'w');
fprintf(fidparam, '%s', swapstr_1);
fclose(fidparam);

fidparam = fopen('[out_path]/[batch_dfn,_,-1]_2.param', 'w');
fprintf(fidparam, '%s', swapstr_2);
fclose(fidparam);
```

We don't count the `repstr_*` string swaps because they are actually being used to replace string in the Amica param file we are writing.

The user provided string swaps are 
* in_path - input directory
* low_bound_hz - high pass value
* high_bound_hz - low pass value
* out_path - output directory

The script opens the `batch_dfn` from `in_path` which represents the name of the input file, runs it through a band pass filter then saves it in `out_path`.

In the next step we will make the configuration for these jobs which will require setting these variables.

## Amica

Amica is a binary program that can be run from the command line. Batch_context is capable of incorporating these into our pipeline as well. You use the .htb file to form the command line call.

Normally Amica is run from the command line like so

`./amica15 amica-default.param`

We can make this into a pipeline htb file the following way.

Make the file `scripts/s02_amica.htb` contain this code

```bash
[dep_path]/[amica_ver] [in_path]/[batch_dfn,_,-1]_1.param
```
Similarly, make `scripts/s03_amica.htb` contain this

```bash
[dep_path]/[amica_ver] [in_path]/[batch_dfn,_,-1]_2.param
```

Then in our configuration file we provide the `dep_path`,`amica_ver`, `in_path` variables. We will do this in the next step.

## Fin

In Fin we load the output of s02_amica and we pass the data from s01_bandpass through the ICA Matrix. We then save it as dfn_fin.set.

```matlab
disp('Loading set file: [batch_dfn,_,-1]_sa.set...');
EEG = pop_loadset('filename', '[batch_dfn,_,-1]_bandpass.set', ...
    'filepath', '[in_path]');
EEG = eeg_checkset( EEG );

disp('Using amicaout_1');
EEG.amica(1).models = ...
    loadmodout15('[out_path]/[batch_dfn,_,-1]_amicaout_1');
EEG.icaweights = EEG.amica(1).models.W;
EEG.icasphere = EEG.amica(1).models.S;
EEG = eeg_checkset(EEG);

disp('Passing EEG data through ICA Matrix');

tmpdata = EEG.data;
tmpindices = find(~sum(isnan(tmpdata)));
EEG.icaact = NaN(size(EEG.icaweights,1), size(tmpdata,2));
EEG.icaact(:, tmpindices) = (EEG.icaweights * EEG.icasphere) * ...
    tmpdata(:, tmpindices);
clear tmpdata;

EEG = pop_saveset( EEG, 'filename', '[batch_dfn,_,-1]_fin.set', ...
    'filepath', '[out_path]');
```
This requires Amica to have loadmodout15 in the Matlab path, this will happen if you use our Amica version or downloaded the loadmodout15.m file from [Jason Palmer's site](https://sccn.ucsd.edu/~jason/amica_web.html)

Save this as `scripts/s04_fin.htb`

In the next step we will make the configuration files for each of the pipeline scripts(.htb files).

*Updated/Verified by Brad Kennedy on 2017-08-15*

[ :arrow_up: Top of Page](#)  
[ :house: Home](home)
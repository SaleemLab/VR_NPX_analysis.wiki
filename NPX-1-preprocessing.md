How NPX1 ephys/bonsai data is preprocessed, aligned and prepared for future analysis

# MATLAB code
go to `main_NPX_data_preprocessing.m` for preprocessing NPX data.


# Main related functions
## 1. Experiment info or mata info extraction

First step is to extract experiment info such as session id, path to ephys, behaivour and spike sorting data and stimulus info.
  

```
 experiment_info = subject_session_stimuli_mapping(SUBJECTS,option);
```
where
- `SUBJECTS` can be one subject or multiple subjects
- `experiment_info` is a nested structure where most experiment/stimuli/ephys parameter for each probe is saved in `experiment_info(nexperiment).stimuli_type(nstimuli).probe(nprobe)` 
- `option = 'bilateral'` will generate field `probe_hemisphere` to indicate probe hemisphere (left = 0 and right = 1)
- `option = 'V1-MEC'` will generate field `probe_V1` and `probe_MEC` to indicate if the probe is from V1 or MEC.
  
In `main_NPX_data_preprocessing.m`, the code will save `experiment_info` for one session in `SUBJECT/SESSION/analysis` folder 
```
save(fullfile(ROOTPATH,'DATA','SUBJECTS',SUBJECT,'analysis','experiment_info'),'experiment_info')
```
  
The code will also save `session_info` for each stimulus of the session in `SUBJECT/SESSION/analysis/StimulusName` folder
```
save(fullfile(session_info.probe(1).ANALYSIS_DATAPATH,'session_info'),'session_info')
```
  
## 2. Extract and align Bonsai and spike data (always aligned relative to probe 1 spikeglx time)

Second step is to extract and align Bonsai and NPX spike data relative to probe 1 spikeglx time. 
- It would first align probe 1 and probe 2 (if there is probe 2)
- Extract and align bonsai data to spikeglx time
- Resample behaviour data to 60Hz
  
For batch processing, multiple sessions
```
 extract_and_preprocess_NPX_batch(experiment_info,Stimulus_type)；
```
or
  For processing one session
```
load(fullfile(ROOTPATH,'DATA','SUBJECTS',SUBJECT,'analysis',SESSION,Stimulus_type,'session_info.mat'))
extract_and_preprocess_NPX(session_info,Stimulus_type)
```

Main steps:
1. Align probes for NPX1
`align_probes_NX1(session_info.probe);`
- This function will align probe 2 AP sample number to probe 1 AP sample number
- input: `session_info.probe`: structure contains key info for loading the relevant ephys data for each probe
- output: `aligned_AP_sample_number` and `scaling_factor` where `aligned_AP_sample_number` is important for getting probe 1 aligned spiketime and LFP.

2. Import bonsai and other behaviour data
Depending on `Stimulus_type`, different function will be evoked
  
If 'OpenField'
```
[Behaviour,~] = import_and_align_Bonsai_OpenField(stimulus_name,options);
```
If 'Masa2tracks'
```
[Behaviour,Task_info,Peripherals] = import_and_align_Masa_VR_Bonsai(stimulus_name,options);
```
else
```
[Behaviour,Task_info,Peripherals]  = import_and_align_visual_stimuli_Bonsai(stimulus_name,options);
```
- Key output: `Behaviour`,`Task_info` and `Peripherals` structure saved as extracted_behaviour, extracted_task_info and extracted_peripherals
- All Bonsai data is aligned to Probe 1 spikeglx time based on Sync pulse
- All spikeglx-aligned Bonsai time is then corrected for each stimulus based on quad/photodiode
- `Peripherals` contains most of the raw behaviour data with the original sampling rate
- `Behaviour` contains behaviour data resampled to 60Hz
- `Task_info` contains meta infomation such as stimulus onset/offset (visual stimuli), reward delivery time, lick time and lap start/end (spatial task) 

  
## 3. Extract clusters

This step is to extract cluster spike time as well as quality metrics and waveform metrics (if spikeinterface) based the clusters.
  
```
options = session_info(n).probe(nprobe);
[clusters_ks2(nprobe) chan_config sorted_config] = extract_clusters_NPX(options,'sorter','KS2','group','all clusters','tvec',Behaviour.tvec,'SR',mean(1./diff(Behaviour.tvec)));
```

- Key output: `clusters` structure
  * For probe 2, when extract spike time, AP sample number is based on aligned probe 1 AP number
  
  
## 4. Determine best channel based on CSD and PSD profile 
  
This step calculates the PSD profile of all channels
- 0-3Hz (slow oscilation)
- 4-12Hz (Theta oscilation)
- 9-17Hz (Spindle)
- 30-60Hz (Low gamma)
- 60-100Hz (Fast gamma)
- 125-300Hz (Ripple)
- 300-600Hz (Higher Frequency component)
  
```
Stimulus_type = 'Checkerboard'; % extract LFP during RUN
SUBJECTS = {'M23017','M23028','M23029','M23087','M23153'};
experiment_info = subject_session_stimuli_mapping(SUBJECTS,'bilateral');
% experiment_info = experiment_info(end);
extract_PSD_profile_batch(experiment_info,Stimulus_type);
```

- Key outputs: **extracted_PSD**
- PSD profile across the channel (using checkerboard data)
- Produce plots for PSD profile for each column (channels that are located at the same x-coord).

```
[lfpAvg(options.probe_no).column,csd(options.probe_no).column,PSD,best_channels] = checkerboard_CSD_profile(options);
    
save_all_figures(options.ANALYSIS_DATAPATH,[]);
save(fullfile(options.ANALYSIS_DATAPATH,"checkerboard_CSD.mat"),'lfpAvg','csd');
```

- Key outputs: **best_channels** and **lfpAvg** and **csd**
- **lfpAvg**: Averaged LFP relative to checkerboard stimuli
- **csd**: 1D approximation of CSD for channels from each column (share same X coord)

```
[LF_FILE imecMeta chan_config ~] = extract_NPX_channel_config(options,[]);
[best_channels{options.probe_no}] = update_best_channels(options,chan_config);
```
- Key outputs: **best_channels**
- Manually determine what columns to process, what regions to determine and what are the best channels and depths based on PSD, CSD and cluster density plot
**best_channels**: best channels and depths for each column (or selected column)

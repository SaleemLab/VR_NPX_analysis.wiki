How NPX1 ephys/bonsai data is preprocessed, aligned and prepared for future analysis

# MATLAB code
go to `main_NPX_data_preprocessing.m` for preprocessing NPX data.


# Main related functions
## 1. Experiment info or mata info extraction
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
- Key output: `Behaviour`,`Task_info` and `Peripherals` structure
- All Bonsai data is aligned to Probe 1 spikeglx time based on Sync pulse
- `Peripherals` contains most of the raw behaviour data with the original sampling rate
- `Behaviour` contains behaviour data resampled to 60Hz
- All spikeglx-aligned Bonsai time is then corrected for each stimulus based on quad/photodiode- Finally, Bonsai data resampled to 60Hz
  
3. Kilosort cluster
```
options = session_info(n).probe(nprobe);
[clusters(nprobe) chan_config sorted_config] = extract_clusters_NPX(options,'group','good clusters','tvec',Behaviour.tvec,'SR',1/mean(diff(Behaviour.tvec)));
```

- Key output: `Cluster` and `spikes` structure
- Cluster spike time and Spike cluster ID
- Cluster time-series sampled at 60Hz
- Compatible with 60Hz-sampled Bonsai **Behaviour**
   
  
> For Probe 2  
> (For probe 2, when **import_KS_spike_times**, AP sample number is based on aligned probe 1 AP number)  
  
  
4. Determine best channel based on CSD and PSD profile 
- Key outputs: **best_channels** and **extracted_PSD**
- PSD profile across the channel (using checkerboard data)
- CSD profile across the channel
- Determine best channels

5. LFP extraction (Maybe not needed for now)
- Key output: **LFP** structure
- For **best **channels, save LFP data downsample at 1250Hz
- Key Bonsai behaviours resampled to 1250Hz

# 1. Experiment info extraction
**subject_session_stimuli_mapping.m** used for mapping subject id, session id, ephys and stimuli information.
Currently, information about each session each experiment is saved in **Z:\ibn-vision\USERS\Masa\recording_info\session_stimuli_table.xlsx**.

Output: 
experiment_info: a structure with nested fields (can be improved in the future)

**Example output**
- experiment_ID: M23087_20231206
- subject: M23087
- session: 20231214
- ANALYSIS_DATAPATH: Z:\ibn-vision\DATA\SUBJECTS\M23087\analysis\20231214
- BONSAI_DATAPATH:
- StimulusName: Saved in cell structure. For each stimulus, what is its name. This is often used to select stimulus-specific analysis
- gFileNum: For each stimulus what is the corresponding g file number.
- probe_number: For each stimulus, what probes are used for recording. 0 is probe 1 (imec0) and 1 is probe 2 (imec1).
- probe_hemisphere: For each probe, which hemisphere is it in. 1 is left and 2 is right.
- **stimuli_type**: stimulus infomation associated with each probe

> **stimuli_type** is a nested stimulus info for each session each stimuli each probe...
> For example, this means you are getting information about third session second stimuli second probe: **experiment_info(3).stimuli_type(2).probe(2)**

> Many information above is repeated inside this nested fields...
> Need tidying in the future. Currently, it is useful because each probe is usually processed separately. 

# 2. Align ephys data if dual probe recording

# 3. Import, align and store Bonsai data
## Wheel

## Lick

## Reward

## Eye data
- **DLC_eye_data**.pupil: 8 points for pupil
- **DLC_eye_data**.eyelid:4 points for eyelid

- Behaviour.pupil_area
- Behaviour.pupil_area_zscore

## Whisker tracking

## Paw/body tracking


##
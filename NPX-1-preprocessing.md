How NPX1 ephys/bonsai data is preprocessed, aligned and prepared for future analysis









# Code logic
1. Experiment info or mata info extraction





2. Import Bonsai and store Bonsai data (aligned relative to spikeglx time)
- For NPX1, if two probes, Probe 2 AP sample number is aligned to Probe 1 AP sample number based on Async Pulse

Key output: **Behaviour** structure
- All Bonsai data is aligned to Probe 1 Async Pulse Onset time
> Time for each bonsai datapoint/frame is aligned based on Aynsch pulse sampled at spikeglx time
- Then, Bonsai data resampled to 60Hz
- All spikeglx-aligned Bonsai time is then corrected for each stimulus based on quad/photodiode

3. LFP extraction

Key output: **LFP** structure
- LFP data Downsampled to 1250Hz
- Key Bonsai behaviours resampled to 1250Hz

4. Kilosort cluster
- Cluster spike time and Spike cluster ID
- Cluster time-series sampled at 60Hz
- Compatible with 60Hz-sampled Bonsai **Behaviour**

# Experiment info extraction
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

# Preprocess and align ephys data

# Import, align and store Bonsai data
# valDecode_V1_Original: Experiment and Data Analysis Code
Code to run and analyse the data for the project "The effect of learned value associations on the neural representation of task-relevant information" (Stone, C., Le Pelley, M. E., Newell, B. R., Chung, E., & Garner, K. G (2026)).
Experimental data available at: https://doi.org/10.5281/zenodo.23969943

# Overview
Participants completed a bespoke task in which they responded to the location of a target stimulus according to a pre-cued response rule. Distractor stimuli signaled the magnitude of reward available for a correct response on each trial, but were otherwise task irrelevant. Behavioural and EEG data were collected. 

This repository contains Python scripts to run the experiment using a PROPixx projector in both "RGB" and "QUAD4X" mode, and Python and R scripts to analyse the data. 

# Repository Structure
```
.
├── analysis/
│    ├── beh.R                                  # Analyse behavioural data
│    ├── eeg.fasterAlgorithm.py                 # Functions for automated EEG preprocessing 
│    ├── eeg_mvpa.R                             # Run statistical analysis and plot results of binary decoding performed in eeg_mvpa.py
│    ├── eeg_mvpa.py                            # Run decoding analysis on EEG data
│    ├── eeg_mvpa_rc_with_ex_trial_counts.py    # Run decoding analysis on data from phase 1 of experiment with trial numbers equated to phase 2 of the experiment
│    ├── eeg_preprocessing_allTrials.py         # Run preprocessing of EEG data
│    ├── eeg_rsa_plot.R                         # Plot results from representational similarity analysis 
│    ├── eeg_rsa_randomVectors.R                # Run permutation testing using randomly generated RDMs and plot results
│    ├── eeg_rsa_run.R                          # Run representational similarity analysis
│    └── my_theme.R                             # Adjust plots
├── exp_code/
│    ├── README.md
│    ├── colorcal.py                            # Functions for interacting with ColorCAL MKII Colorimeter
│    ├── colorcal_test.py                       # Get luminance values of stimuli from colorimeter
│    ├── dithering_test.py                      # Test for dithering if using PROPixx pixel mode triggers 
│    ├── evt.txt                                # Python virtual environment file for experimental code
│    ├── propixx_functions.py                   # Functions for presenting stimuli using the PROPixx
│    ├── triggers.txt                           # List of EEG triggers
│    ├── val_decode_ppx.py                      # Main experiment script in PROPixx RGB mode
│    ├── val_decode_ppx_QUAD4X.py               # Main experiment script in PROPixx QUAD4x mode
│    ├── val_decode_ppx_demo.py                 # Demo script in PROPixx RGB mode
│    └── val_decode_ppx_demo_QUAD4X.py          # Demo script in PROPixx QUAD4X mode
└── .gitignore
```

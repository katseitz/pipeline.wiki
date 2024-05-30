Welcome to the pipeline wiki! This is the base pipeline that I (Kat) have been using for converting data to bids, preprocessing and processing MRI data. These scripts were used for transitions data, and versions exist for RADAR and Foundations, as well.  On the left, you will see tabs that map onto the folders in the scripts repository. 

The data preprocessing pipeline is broken up into steps:

1. converting the dicoms into bids format,
2. quality checking and preprocess the data using fmriprep, and
3. process the data depending on research question.



Directory format

```bash
../b1108/studies/transitions

├── scripts

└── data

│   ├── raw/neuroimaging 
│   │   ├── bids
│   │   │   ├── sub-t1001
│   │   │   ├── sub-t1002
│   │   │   ├── sub-t1003
│   │   │   └── ...         
│   ├── preprocessed/neuroimaging 
│   │   │   ├── fmriprep output
│   │   │   ├── freesurfer output
│   │   │   ├── mriqc output
│   │   │   └── work directory
│   └── ... 
│   ├── processed/neuroimaging 
│   │   │   ├── AIB network output
│   │   │   └── MID contrast output
│   └── ... ```
```

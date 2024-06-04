# General Purpose

# `23_2_nofmap.sh`
In T1W images, fmriprep corrects intensity nonuniformity, skull-strips, segments, and normalizes images to MNI space(s). For functional MRI, images are slice-timed corrected, resampled into their native space, co-registered to the T1-weighted reference image, and then resampled into the standard space. This script requires a [bids filter file](https://fmriprep.org/en/23.2.3/faq.html#how-do-I-select-only-certain-files-to-be-input-to-fMRIPrep), which is a JSON file that describes a custom BIDS filter for selecting files with PyBIDS.

Please note, to use this file, the allocation ID will need to be changed in the slurm header. 

# `2_mriqc.sh`

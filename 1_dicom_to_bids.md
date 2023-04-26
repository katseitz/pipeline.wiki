# General purpose
This folder allows us to take an unzipped directory of dicoms and convert them into bids format. Bids formatting is critical for moving forward on other preprocessing steps, as other packages expect bids formatting. We scripted this ourselves because bidskit was failing for scans from the UGA GE scanner. It also provided us with more flexibility to manage anomalies. 

# 1_dic_to_nifti.sh
Creates `/projects/b1108/studies/transitions2/data/raw/neuroimaging/bids/sub-$SUB/ses-1` folder, and then call dicom to bids conversion on each dicom subfolder in `projects/b1108/studies/transitions2/data/raw/neuroimaging/dicoms/uncompressed/$SUB`. Note that we have to traverse to levels deep on the dicom to nifti call because in the uncompressed folder, the directory structure is `tXXXX/txxxx/SCAN/DICOMS` or `tXXXX/exxxx/SCAN/DICOMS`

# 2_nifti_to_bids_naming.py 
For a single participant, renames scans in `/projects/b1108/studies/transitions2/data/raw/neuroimaging/bids/sub-$SUB/ses-1` to conform with bids naming, and then moves them to the proper folder (anat, fmap, or func). It also adds the intended for field to all functional scans, as per bids conventions. 

# 3_deface.sh
Calls pydeface on the anatomical .nii.gz for a single sub, and then copies the defaced image over the non-defaced T1W. 

# 4_add_intended_for.py 
For a single participant, adds the intended for field for fmap jsons. This script needs to be modified for participants who have fmaps that do not apply to multiple scans OR two sets of fmaps due to a scan restart during functional scans. 

# 5_bids_validate.sh
Calls the bids validator on the entire `/projects/b1108/studies/transitions2/data/raw/neuroimaging/bids/` directory. 

# 99_dicom_to_bids_caller.sh
Calls scripts 1-5 for a single participant. 

# 999_bids_whole_dir.sh
Calls 99 for all particpants in the uncompressed folder who do not exist in `/projects/b1108/studies/transitions2/data/raw/neuroimaging/bids/`. It purposefully ignores t1120, t1123, t1135 and t1140 as they must be curated manually. 



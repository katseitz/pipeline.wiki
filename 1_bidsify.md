# General purpose
These scripts allow us to take raw dicom data and convert it to the bids format. **Please note, these scripts must be run locally on your computer as quest is not HIPPA compliant.** To do so, download this folder locally, and change file paths to reflect your local files paths. At the same directory structure as your 1_bidsify scripts folder, you must also have a bids folder and a dicoms folder with a compressed and uncompressed sub-folder.

# 0_unzip_dicoms.py
Iterates through the `dicoms/compressed/` folder and unzips each set of zipped up dicoms and moves them into the `dicoms/uncompressed` folder. This script will error out if the participant_id in the dicom header does not match the participant ID in the zipped up dicom file name. This will also be noted by the unzipped participant folder being named `participant_id_TEMP`.

# 1_dic_to_nifti.sh
Creates a bids compliant subject and session folder, and then call dcm2niix to convert each dicom subfolder into its corresponding .nii.gz and .json pair. Note that depending on the dicom folder substructure, this script might have to be edited to look in the correct subfolder for the dicoms.

# 2_nifti_to_bids_naming.py 
For a single participant, renames scans in `/projects/b1108/studies/transitions2/data/raw/neuroimaging/bids/sub-$SUB/ses-x` to conform with bids naming, and then moves them to the proper folder (anat, fmap, or func). 

# 3_deface.sh
Calls pydeface on the anatomical .nii.gz for a single sub, and then copies the defaced image over the non-defaced T1W. This script also removed any files that were not converted

# 4_add_intended_for.py 
For a single participant, adds the intended for field for fmap jsons. This script needs to be modified for participants who have fmaps that do not apply to multiple scans OR two sets of fmaps due to a scan restart during functional scans. 

# 5_mid_event_tsv_creator.py 
Reads through MID e-prime output and generated bids-compliant event.tsv files. One event.tsv per run of MID. 

# 6_bids_validate.sh
Calls the bids validator on the entire `/projects/b1108/studies/transitions2/data/raw/neuroimaging/bids/` directory. 

# 7_single_sub.sh
Calls scripts 1-5 for a single participant. 

# 8_all_subs.sh
Calls 99 for all participants in the uncompressed folder who do not exist in `/projects/b1108/studies/transitions2/data/raw/neuroimaging/bids/`. It purposefully ignores t1120, t1123, t1135 and t1140 as they must be curated manually. 



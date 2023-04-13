# General purpose:
Take zipped or tarred dicoms and get them in the unzipped and into a folder named with thheir participant ID, which is the format for 1_dicom_to_bids. 

# 0_fresh_start.sh
deletes everything in the `~/dicoms/uncompressed/` folder to allow for a fresh start while preprocessing. 

# 1_unzip_dicoms.py 
Unzips or untars all dicoms from the ~/dicoms/compressed/ folder and moves them to a `/dicoms/uncompressed/PID` folders. When called, will only unzip participants that do not have a corresponding `/dicoms/uncompressed/PID` folder. For transitions, this script ignores participants t1120, t1123, t1135, t1140 because these participants were sent in two separate zips. These participants were unzipped and rearranged manually to match the format of other scans. Maybe one day, I'll hard code that...

# 1a_unzip_caller.sh 
allows us to submit script 1 as a slurm job
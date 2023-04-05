# There are three scripts in this folder. 

`0_fresh_start`: deletes everything in the `~/dicoms/uncompressed/` folder to allow for a fresh start while preprocessing. 

`1_unzip_dicoms`: unzips or untars all dicoms from the ~/dicoms/compressed/ folder and moves them to a `/dicoms/uncompressed/PID` folders. When called, will only unzip participants that do not have a corresponding `/dicoms/uncompressed/PID` folder. For transitions, this script ignores participants t1120, t1123, t1135, t1140 because these participants were sent in two separate zips. These participants were unzipped and rearranged manually to match the format of other scans. Maybe one day, I'll hard code that...

`1a_unzip_caller`: allows us to submit script 1 as a slurm job
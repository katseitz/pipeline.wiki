Welcome to the pipeline wiki! This is the base pipeline that Kat is working on building for transitions data. It will be lifted and shifted for foundations and RADAR. We ended up programming a pipeline to streamline the preprocessing of HARP and remove the guesswork on why open-source BIDS-formatting packages were failing. On the left, you will see tabs that map onto the folders in the code repository. 

The data preprocessing pipeline is broken up into steps:

0. loading in data and getting it into a readable format,
1. converting the dicoms into bids format,
2. quality checking the data, and
3. beginning first level models.
